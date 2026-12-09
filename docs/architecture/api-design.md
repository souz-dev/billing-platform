# API Design — proposta contract-first
- /v1: integradores com API key escopada por tenant/env.
- /management/v1: dashboard com sessão e RBAC.
- /portal/v1: sessão do cliente via magic link.
- /webhooks/v1: callbacks de provedores autenticados.

JSON snake_case, centavos BRL, timestamps UTC e calendário America/Sao_Paulo, cursor, RFC9457, request_id. UUIDv7 proposto. Tenant derivado da credencial, nunca confiado ao body.

POST /v1/billings: Idempotency-Key obrigatório, account_code e plano ativo, 202 após commit billing+outbox; repetição equivalente retorna resultado existente; corpo diferente 422. GET /v1/billings e /v1/accounts/{account_code}/access. Uso individual/lote, autorização/reserva/confirmação e subscriptions terão contratos definidos por milestone. Replay e configuração webhook no management. OpenAPI 3.1 incremental; não há spec executável ainda. Validar códigos de erro, scopes e schemas antes de implementar.
