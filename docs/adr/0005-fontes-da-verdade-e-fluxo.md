# ADR 0005 — Fontes da verdade e fluxo de tarefas
Status: Aceito — decidido por Hiago em 2026-12-09.

## Decisão
- **Git (GitHub) é a fonte da verdade técnica:** especificações, requisitos refinados, contratos (OpenAPI, eventos), código, migrations, ADRs, planos de implementação e instruções dos agentes (`CLAUDE.md`, `AGENTS.md`).
- **Notion é a fonte da verdade de gestão:** tasks, milestones, status, prioridade, dependências, PRs e acompanhamento.
- Páginas técnicas no Notion são resumos com referência ao arquivo no Git. Em conflito de conteúdo técnico, vale o Git; a divergência é registrada e corrigida no Notion. Em conflito de status/prioridade, vale o Notion.
- Nenhum agente resolve divergência silenciosamente.

## Fluxo de status (Engineering Tasks)
`Backlog → Planning → Ready → In Progress → Code Review → Testing → Done`; `Blocked` a qualquer momento.
- **Planning:** plano técnico `docs/implementation-plans/BIL-XXX.md` em elaboração ou aguardando aprovação.
- **Ready:** plano técnico aprovado por Hiago **e** dependências atendidas (tasks em `Depends On` concluídas). Nenhum agente move uma task para Ready sem essas duas condições.
- **Done:** somente com evidências conforme `docs/planning/definition-of-done.md` e validação humana.

## Consequências
- Mudanças técnicas exigem PR no Git antes de atualizar o resumo no Notion.
- Não há sincronização automática; a consistência é verificada a cada planejamento e revisão.
