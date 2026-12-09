# Roadmap
Backlog de 141 tasks no [Notion](https://app.notion.com/p/43148732494c819596e9d4fe7e067c73). Sem prazos comprometidos.
| Marco | IDs | Quality gate |
|---|---|---|
| M00 Foundation | 001–014 | Compose, migrations, job, CI |
| M01 Identity | 015–026 | dois tenants, isolamento e revogação |
| M02 Catalog | 027–037 | account_code único, versão imutável, cópia |
| M03 Billing | 038–052 | 202, 100 duplicatas, recuperação Redis e worker |
| M04 Payments | 053–067 | Pix sandbox, split, dedup e unknown |
| M05 Communications | 068–084 | HMAC, replay, cinco endpoints, allowlist |
| M06 Subscriptions | 085–097 | ativação paga, âncora, renovação e cancelamento |
| M07 Metering | 098–114 | concorrência, divergência, rating R$399 |
| M08 Portal | 115–121 | magic link e isolamento |
| M09 Monetization | 122–128 | taxas históricas, limites e conciliação |
| M10 Readiness | 129–141 | restore, carga, segurança e go-live |

v0.1 após M05; v0.2 após M07; v1.0 após M10. Revisar POC Asaas cedo e incluir backlog frontend antes de declarar MVP. BIL-001: pnpm Workspaces, estrutura mínima, sem pacotes vazios; sem Turborepo/Nx (ADR 0003).

## M00 — dependências e paralelização
Dependências registradas no campo "Depends On" do Notion (gestão). Ready exige plano aprovado e dependências concluídas (ADR 0005).

| Task | Depende de | Onda |
|---|---|---|
| BIL-001 Monorepo pnpm Workspaces | — | 1 |
| BIL-004 TypeScript, ESLint, Prettier | 001 | 2 |
| BIL-011 Vitest e Testcontainers | 004 | 3 |
| BIL-002 API NestJS/Fastify | 004, 011 | 4 |
| BIL-003 Worker independente | 004, 011 | 4 |
| BIL-012 GitHub Actions | 004, 011 | 4 |
| BIL-005 Docker Compose (API, worker, PostgreSQL, Redis) | 002, 003 | 5 |
| BIL-008 Validação de env | 002, 003 | 5 |
| BIL-009 Pino e correlation ID | 002, 003 | 5 |
| BIL-006 PostgreSQL e Drizzle | 008, 011 | 6 |
| BIL-007 Redis e BullMQ | 008, 011 | 6 |
| BIL-010 Health e readiness | 006, 007, 009 | 7 |
| BIL-013 Bull Board protegido | 002, 007, 008 | 7 |
| BIL-014 Documentação local | 005, 010, 012, 013 | 8 |

Caminho crítico: 001 → 004 → 011 → 002 → 008 → 006 → 010 → 014.

Notas de revisão (2026-12-09): BIL-005 inclui contêineres de API e worker, por isso depende de 002/003. BIL-006/007 testam contra PostgreSQL/Redis via Testcontainers (011) e não dependem do Compose. BIL-011 continua bloqueando 002/003: ambas precisam de test runner para cumprir a DoD (teste de bootstrap da API com Fastify inject, teste de bootstrap do worker); a alternativa — cada app configurar Vitest — duplicaria a responsabilidade da 011. O custo é uma task pequena no caminho crítico; o plano da 011 deve manter-se mínimo (config Vitest + smoke Testcontainers). Tasks na mesma onda podem rodar em paralelo em branches separadas; conflitos esperados em `package.json` raiz e `pnpm-lock.yaml` são resolvidos por rebase e `pnpm install` após o merge da primeira. Alterações em contratos compartilhados (schema de env da BIL-008) serializam: quem chega depois rebaseia.

## Backlog complementar de frontend
O backlog atual tem apenas 2 tasks Frontend, insuficiente para dashboard e portal Next.js. Antes de declarar MVP, criar backlog complementar com IDs a partir de BIL-142, sem renumerar tasks existentes. Pendente de planejamento (ADR 0002).
