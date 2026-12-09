# System Design — baseline
Monorepo pnpm Workspaces; modular monolith Node.js/TypeScript, NestJS/Fastify; API e worker processos separados. Next.js dashboard e portal. PostgreSQL/Drizzle, Redis/BullMQ, Better Auth, Pino. Docker Compose local, Caddy TLS e OCI Always Free como hipótese de deploy; Resend sujeito a quota. Sem Turborepo/Nx (ADR 0003).

API → transação PostgreSQL (estado + outbox) → relay → BullMQ → worker → transação (inbox + efeito + novos eventos). Chamadas Asaas fora da transação; reconciliação para resultados desconhecidos. Webhook e email consumidores independentes.

Começar com apps/api e apps/worker; extrair packages apenas quando houver compartilhamento real. Sem Kafka, Kubernetes, microsserviços ou event sourcing na fundação. Frontend e infraestrutura evoluem por necessidade. Deploys independentes não exigem multi-repo.
