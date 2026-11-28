# Deploy do CESJO SGI no cluster on-prem

> **Diagrama:** Atlas `docs/infrastructure/onprem/cesjo-arquitetura.md` / PNG `cesjo-arquitetura.png`.
>
> **No ar em 28/11/2026:** <https://cesjo.therash.com.br> (HTTP 200; login do Coordenador
> `coordenacao` validado, com troca de senha obrigatória no primeiro acesso). O deploy local
> (homelab + containerd) foi usado enquanto o ARC não recebia os jobs; o pipeline deste PR
> substitui as imagens. Runbook no Atlas: `docs/infrastructure/onprem/cesjo-operacao.md`.


Este diretório é aplicado pelo workflow **Deploy homologação** (`.github/workflows/deploy.yml`)
no runner `k8s-test-docker` do ARC. O CI (`ci.yml`) roda os testes no ARC; o compose completo
(`implantacao`) e o Playwright continuam no GitHub-hosted por enquanto.

## O que o deploy faz

1. Builda `backend/Dockerfile` e `frontend/Dockerfile` e publica no GHCR:
   `ghcr.io/thera-org/cesjo-backend:homolog` e `ghcr.io/thera-org/cesjo-frontend:homolog`.
2. Cria/atualiza o pull secret `ghcr-pull` no namespace `cesjo`.
3. Aplica `pvc.yaml`, `backend.yaml`, `frontend.yaml` e o `ingress.yaml` com o host renderizado.
4. Aguarda o rollout e publica `https://<CESJO_HOST>` no resumo da execução.

O backend roda 1 réplica no `onprem3` (PVC `local-path` dos arquivos cifrados) e usa o
Postgres compartilhado (`postgres.database.svc.cluster.local:5432/cesjo`). O frontend é o
Caddy com o Angular; o `/api` e o `/saude` são proxy para `cesjo-backend:8080`.

## Pré-requisitos (feitos uma vez, no Atlas)

- Namespace `cesjo` e Secret `cesjo-db` (contrato `SPRING_DATASOURCE_*`, `SGI_*`) — `ops/k8s/onprem/apps/cesjo/`.
- ServiceAccount `cesjo-deployer` com `edit` no namespace `cesjo` — `ops/k8s/onprem/apps/cesjo/ci.yaml`.
- Router `cesjo` no Traefik do `vps0` (host → `https://10.91.0.21:443`), TLS Cloudflare.
- Registro DNS `cesjo.therash.com.br` (CNAME para `hub.therash.com.br`, proxied).
- Secrets no GitHub do repo:
  - `CESJO_KUBECONFIG`: kubeconfig do `cesjo-deployer` (server `https://kubernetes.default.svc`).
- **GHCR público:** o repo é público e o workflow marca os pacotes como públicos; o cluster puxa sem PAT.
  Se um dia as imagens forem privadas, crie um pull secret `ghcr-pull` e devolva `imagePullSecrets` nos Deployments.
- Variable `CESJO_HOST` (opcional; default `cesjo.therash.com.br`). O mesmo host tem de estar no
  router do `vps0`; ao trocar, mude os dois.

## Rodar

- Automático: merge na `main` com o CI verde.
- Manual: `gh workflow run deploy.yml --repo thera-org/cesjo --ref main`.

## Primeira subida

O Flyway aplica as migrações V1..V60 no banco `cesjo`. A primeira conta de Coordenador vem de
`SGI_COORDENADOR_LOGIN`/`SGI_COORDENADOR_SENHA` (Secret `cesjo-db`, gerado no Atlas em
`~/.config/atlas/postgres-shared.env`). Troque a senha no primeiro acesso.

## Observações

- O PVC `cesjo-arquivos` é `local-path` e fica preso ao `onprem3`. Não mova o backend de nó sem
  migrar os arquivos.
- O backup do banco/arquivos ainda não está no k8s (issue #457 do Atlas); o repo tem o container
  restic de referência em `deploy/backup/`.
- O Ingress usa `websecure` no Traefik do cluster; o TLS público é do `vps0` e o cluster usa o
  certificado default (o `vps0` confia via `insecure-skip-verify` na rede `wg1`).
