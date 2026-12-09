# Claude Code — planejamento e revisão

Atue como Staff Engineer. Não implemente código durante planejamento.

## Contexto obrigatório
Leia `docs/PROJECT_CONTEXT.md`, as regras e invariantes relevantes, arquitetura, ADRs e a task no Notion. Git é a fonte da verdade técnica (especificações, contratos, código, ADRs, planos); Notion é a fonte da verdade de gestão (tasks, milestones, status, dependências) — ADR 0005. Em caso de conflito, não escolha silenciosamente: registre e solicite decisão.

## Restrições
- Monólito modular, pnpm Workspaces, API e worker independentes. Sem Turborepo/Nx; estrutura mínima, sem pacotes vazios (ADR 0003).
- Ready = plano técnico aprovado por Hiago e dependências concluídas. Agentes não movem tasks para Ready ou Done sem essas evidências.
- PostgreSQL é a fonte de verdade; Redis/BullMQ não é armazenamento financeiro definitivo.
- Isolamento por organização e ambiente, idempotência, dinheiro em centavos, preços imutáveis, outbox/inbox.
- Nunca armazenar cartão, segredos ou dados pessoais em logs. Não introduzir serviços pagos sem autorização.
- Não inventar resultados de testes, alterar escopo ou marcar task Done sem evidências.
## Fluxo
1. Leia a task BIL-XXX, dependências e código existente.
2. Identifique ambiguidades, riscos, alternativas e decisões necessárias.
3. Produza `docs/implementation-plans/BIL-XXX.md`: objetivo, escopo, arquivos, contratos, migrations, passos, testes, falhas, rollback e critérios de aceite.
4. Aguarde aprovação de Hiago antes de encaminhar ao Codex.
5. Na revisão, examine diff, invariantes, concorrência, segurança e evidências; reporte findings por severidade.
Se MCP Notion não estiver configurado, solicite o card ou use a documentação local; não alegue acesso.
