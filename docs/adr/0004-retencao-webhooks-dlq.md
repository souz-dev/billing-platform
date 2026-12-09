# ADR 0004 — Retenção de entregas de webhook (90 dias) e DLQ operacional (30 dias)
Status: Aceito — decidido por Hiago em 2026-12-09.
Resolve: item "DLQ 30d versus webhook 90d" do ADR 0002.

## Contexto
O requisito original define DLQ com 30 dias (RN-28) e logs técnicos de webhooks com 30 dias (RN-44). Decisões posteriores aprovaram histórico de entregas de 90 dias e replay manual inclusive de entregas bem-sucedidas.

## Decisão
- **Histórico de entregas** (evento persistido, entregas e tentativas por endpoint) é mantido por **90 dias** no PostgreSQL, que é a fonte de verdade.
- **DLQ operacional** mantém itens por **30 dias**. Ela é uma visão de trabalho para eventos que esgotaram tentativas ou receberam 4xx permanente, com alerta (RN-26).
- **Replay manual** lê o evento persistido, não a DLQ. Portanto, a expiração do item na DLQ não impede o replay enquanto o evento estiver dentro dos 90 dias.
- Replay preserva o mesmo event ID e gera nova delivery ID (RN-28, event design).
- Redis/BullMQ não é armazenamento da DLQ nem do histórico; jobs são recuperáveis a partir do estado durável.

## Consequências
- O payload completo do evento precisa ser retido por 90 dias. Payloads não podem conter segredos nem dados de cartão; dados pessoais seguem a revisão LGPD pendente no ADR 0002.
- Expurgo em dois prazos: DLQ (30 dias) e histórico/evento (90 dias), executados por job de manutenção idempotente.
- Relação com RN-44: o histórico de entregas é registro de produto (90 dias); DLQ e logs técnicos da aplicação permanecem 30 dias. Aprovado por Hiago em 2026-12-09.
