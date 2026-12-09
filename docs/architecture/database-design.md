# Database Design — proposta lógica
PostgreSQL schemas por domínio. Tabelas candidatas (não migrations finais):
- identity: users, sessions, accounts, verifications, memberships, api_keys
- tenancy: organizations, environments, financial_onboardings, provider_accounts
- customers: customers, customer_addresses, portal_tokens, portal_sessions
- catalog: plans, plan_versions, pricing_components, pricing_tiers, plan_publications
- subscriptions: subscriptions, billing_cycles, subscription_changes, subscription_status_history
- usage: usage_events, usage_aggregates, spending_budgets, usage_reservations, usage_adjustments, rating_results, usage_incidents
- billing: billings, billing_status_history, invoices, invoice_items
- payments: payments, payment_attempts, payment_authorizations, refunds, payment_splits, provider_events, reconciliation_records
- entitlements: subscription_access, access_status_history
- communications: webhook_endpoints, webhook_subscriptions, webhook_deliveries, webhook_attempts, notifications, notification_attempts, notification_preferences, sandbox_email_recipients
- platform: saas_plans, saas_plan_versions, org_subscriptions, platform_fees, invoices, payments
- system: outbox_events, outbox_deliveries, inbox_messages, idempotency_keys, dead_letters, audit_logs

Escopo organization_id/environment_id e FKs compostas; RLS FORCE com role sem bypass e contexto transacional, testes de pool. Unique account_code escopado; unique emissão subscription/cycle/purpose; partial unique pagamento ativo; unique inbox event/consumer. Reserva via UPDATE condicional atômico; confirmação registra real e incidente. Outbox leases SKIP LOCKED; inbox e efeito na mesma tx. Replay manual novo delivery_id, mesmo event_id; unique automático parcial. Valores bigint centavos e numeric para tarifas. Particionar uso somente após medir; dedup global separado se necessário. Backups e restore testados.
