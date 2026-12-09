# ADR backlog — decisões abertas
Registro canônico de decisões pendentes (ADR 0005). Espelhado no Notion em "Risk & Open Decisions". Última sincronização: 2026-12-09.
Nenhum item em "Abertas" deve ser resolvido implicitamente por agente. Propostas listadas aqui não são decisões aprovadas.

## Resolvidas
- Turborepo/Nx → não adotados; pnpm Workspaces (ADR 0003).
- DLQ 30d versus histórico de webhook 90d → ADR 0004.
- Cancelamento ao final do ciclo → suportado junto com o imediato; mantém acesso e teto até o fim do ciclo (`docs/requirements/business-rules.md`, decisões posteriores 2026-12-09).
- RN-44 versus histórico 90d → DLQ e logs técnicos 30 dias; histórico de entregas 90 dias (ADR 0004).
- Fontes da verdade Git/Notion e significado de Ready → ADR 0005.

## Abertas

### Gateway e pagamentos
- POC Asaas: split/subcontas, KYC, idempotência, Pix Automático, cartão recorrente, conciliação. (repo + Notion)
- Conciliação de pagamento com resultado desconhecido (timeout/unknown) antes de retry. (Notion)
- Chargeback e taxas. (repo)

### Assinaturas, consumo e reservas
- Primeiro pagamento após ciclo completo expirado / pagamentos após fim do ciclo original. (repo + Notion)
- Política de reservas expiradas e resolução de divergência. (repo + Notion)
- Acesso/saldo agregado: definição. (repo: "acesso agregado"; Notion: "saldo agregado")
- RN-56 assentos versus escopo minutos/unidades. (repo)
- RN-17 override do teto. (repo)
- Detalhamento de proration (RN-21 decidida no original; execução pendente). (repo)
- Cancelamento ao final do ciclo: reversão de cancelamento agendado antes do fim do ciclo. (novo, 2026-12-09)

### Webhooks e comunicação
- Limiares numéricos de suspensão de endpoints com falhas recorrentes. (repo + Notion)
- Agenda de retry de webhook 0/1m/5m/15m/1h/4h/12h/23h com jitter — **proposta**. (event design)
- Limites numéricos de rate limit — **proposta**. (Notion Event Design)

### Plataforma, legal e operação
- Validação jurídica LGPD e retenção (inclui payloads de webhook retidos por 90 dias). (repo)
- Preços e limites SaaS em piloto. (repo)
- Infraestrutura gratuita: SLA, RPO, RTO e metas de recuperação. (repo + Notion)
- Backlog complementar de frontend (dashboard e portal Next.js): apenas 2 tasks Frontend no backlog atual; novas tasks recebem IDs a partir de BIL-142, sem renumerar. (repo + roadmap)
