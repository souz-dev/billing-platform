# ADR 0003 — Monorepo com pnpm Workspaces, sem Turborepo/Nx
Status: Aceito — decidido por Hiago em 2026-12-09.
Substitui: menção "Turborepo opcional" do ADR 0001.

## Contexto
O ADR 0001 deixou Turborepo como refinamento opcional, e a task BIL-001 no Notion citava "pnpm e Turborepo". A divergência precisava de decisão explícita antes da fundação.

## Decisão
- Monorepo First e Modular Monolith First: um repositório, uma base de código de domínio, API e worker como processos independentes.
- Gerenciador: pnpm Workspaces. Turborepo, Nx ou outro orquestrador de tarefas não são adotados neste momento.
- Estrutura mínima e evolutiva: um diretório só existe quando tem código real. Sem pacotes vazios, sem `packages/*` especulativo, sem abstrações prematuras.
- `apps/api` e `apps/worker` nascem nas tasks BIL-002 e BIL-003. Pacotes compartilhados são extraídos apenas quando houver compartilhamento real entre os dois processos (ex.: schema de banco), com justificativa no plano da task.
- Versões de Node.js e pnpm fixadas no repositório; lockfile versionado.

## Consequências
- Execução de tarefas via `pnpm -r`/`--filter`; sem cache remoto ou incremental de build.
- Menos dependências e configuração na fundação; CI pode ser mais lenta conforme o monorepo crescer.
- Critério de revisão: reabrir esta decisão somente com evidência medida (tempo de CI/build) ou necessidade de grafo de tarefas que `pnpm -r` não atenda. Nova adoção exige novo ADR.
