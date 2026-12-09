# ADR 0001 — baseline arquitetural
Status: direção acordada; detalhes em revisão.
Decisão: monorepo e monólito modular, PostgreSQL como verdade, Redis/BullMQ, outbox/inbox, Asaas v1. Motivo: simplicidade operacional, consistência e baixo custo. Consequências: isolamento modular obrigatório; filas não substituem persistência; infraestrutura gratuita não garante SLA. Turborepo opcional é refinamento proposto. Revisar antes de adicionar serviços ou custos.
