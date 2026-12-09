# Domain Design
| Contexto | Responsabilidade |
|---|---|
| Identity & Tenancy | usuários, memberships, organizações, ambientes, API keys |
| Customers | clientes e account_code |
| Catalog | planos, versões, componentes e faixas |
| Subscriptions | contrato, ciclo, âncora, mudanças e cancelamento |
| Usage | eventos, reservas, agregação, rating, ajustes |
| Billing | processo de billing, invoice e itens |
| Payments | tentativas, gateway, split, reconciliação |
| Entitlements | acesso por assinatura e visão agregada |
| Communications | webhooks, emails, tentativas |
| Platform Monetization | planos SaaS e taxas |

DDD pragmático: domain/application/infrastructure conforme necessidade; interfaces públicas entre módulos; não importar repositório interno de outro contexto. Billing é processo; invoice obrigação; payment tentativa; subscription contrato; spending budget autorização. Itens: recurring_fee, usage_overage, one_time_fee, proration, adjustment, discount. Regras de acesso agregado e proration detalhada precisam de especificação.
