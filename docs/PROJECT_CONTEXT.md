# Project Context
## Produto
Billing SaaS brasileiro, multi-tenant, BRL, Asaas único gateway v1. API pública, painel da empresa e portal. Infra inicial sem custo fixo pretendido, sem garantia de disponibilidade.
## Decisões posteriores ao documento original
- Cadastro self-service; sandbox desde signup, produção financeira após KYC. Isolamento de todos os dados por organização e ambiente.
- Billing avulso vinculado a plano; várias assinaturas independentes inclusive mesmo plano; uma invoice por assinatura por emissão.
- Ciclos mensal/trimestral/anual; base futura antecipada e excedente anterior na próxima invoice; medição segue ciclo.
- Teto obrigatório por assinatura apenas para variável; reserva atômica, consumo real acima da reserva registrado, bloqueio de novas autorizações e alerta.
- Ativação após primeiro pagamento confirmado, preservando âncora original. Cancelamento imediato ou ao final do ciclo; em ambos, sem estorno automático da base antecipada e com faturamento do consumo pendente.
- Até cinco webhooks por ambiente; replay inclusive sucesso; histórico de entregas 90 dias e DLQ operacional 30 dias, com replay possível durante os 90 dias (ADR 0004); suspensão temporária por falhas consecutivas e aviso. E-mail da plataforma, sandbox apenas destinatários autorizados.
- Monorepo com pnpm Workspaces, sem Turborepo/Nx; estrutura mínima e evolutiva (ADR 0003).
- Cópia de configuração de plano sandbox para produção, novo ID/versão. Portal magic link.
## Hierarquia e lacunas
O arquivo original está preservado em requirements/source-requirements.md. As decisões posteriores acima refinam o original. Não presumir resolução de divergências (lista canônica em adr/0002-open-decisions.md): assentos RN-56 versus escopo minutos/unidades; override de teto RN-17; pagamento após ciclo inteiro expirado; regras numéricas de suspensão; viabilidade Asaas. Valores comerciais são hipóteses. RN-21 upgrade proporcional está explicitamente decidido no original, detalhes de execução pendentes.
## Trabalho
Notion: https://app.notion.com/p/43148732494c81c892b6ef1726611749. Backlog inicial 141 tasks; critérios detalhados por task ainda pendentes; backlog complementar de frontend pendente (novos IDs a partir de BIL-142). Git é a fonte da verdade técnica (especificações, contratos, código, ADRs); Notion é a fonte da verdade de gestão (tasks, milestones, acompanhamento) — ADR 0005. Ready = plano técnico aprovado e dependências atendidas. Não há sincronização automática configurada.
