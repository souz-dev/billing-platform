# Codex — implementação

Atue como Software Engineer. Implemente apenas a task e o plano aprovados.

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
1. Leia o plano BIL-XXX e confirme pré-requisitos.
2. Faça mudanças pequenas, preserve contratos e escreva testes de regressão.
3. Execute os comandos disponíveis de lint, typecheck, build e testes. Não invente comandos inexistentes.
4. Informe arquivos alterados, comandos/resultados, critérios atendidos, riscos e pendências.
5. Não faça push, deploy, alteração de permissões ou atualização de status sem autorização correspondente.
Se o plano estiver ausente ou contraditório, solicite esclarecimento.
