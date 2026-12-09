# Event Design
Envelope interno: id, type, version, organizationId, environmentId, environment, aggregate(type,id,version), correlationId, causationId, occurredAt, payload. Payload público snake_case sem segredos.

billing.queued → worker invoice + webhook; billing.invoice_created → payment + webhook; billing.pending_payment → email + webhook; payment.confirmed → billing.paid → entitlement + email + webhook. Outbox transacional, relay recuperável, inbox idempotente. At-least-once, sem garantia de ordem. Redis pode perder jobs: recuperar a partir de estado durável no PG.

Filas propostas por ambiente: billing, payments, subscriptions, metering, rating, webhooks, emails-auth, emails-transactional, onboarding, reconciliation, maintenance. Criar conforme uso. Retry técnico separado de retry comercial.

Webhook: até 5 endpoints/env; HMAC SHA256 timestamp.rawBody, headers X-Webhook-Id, X-Webhook-Delivery-Id, X-Webhook-Timestamp, X-Webhook-Signature (v1=hex), X-Webhook-Attempt. 2xx até 10s; 4xx exceto 429 permanente; 429/5xx/rede retry. Até 8 tentativas em 24h, proposta de agenda 0/1m/5m/15m/1h/4h/12h/23h com jitter limitado à janela. DLQ, replay inclusive sucesso, mesmo event ID e nova delivery. Histórico de entregas 90 dias; DLQ operacional 30 dias; replay lê o evento persistido e funciona durante os 90 dias (ADR 0004). Suspender endpoint reincidente e notificar; limiares ainda pendentes. SSRF, sem redirects, validação DNS/IP.

Email independente, marca da plataforma, allowlist sandbox, quota compartilhada com prioridade autenticação. Pagamento unknown exige conciliação. Uso acima da reserva registra fato, bloqueia e alerta.
