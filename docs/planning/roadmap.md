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

v0.1 após M05; v0.2 após M07; v1.0 após M10. Revisar POC Asaas cedo e incluir backlog frontend antes de declarar MVP. BIL-001: pnpm Workspaces, estrutura mínima, sem pacotes vazios; Turborepo opcional sujeito à aprovação.
