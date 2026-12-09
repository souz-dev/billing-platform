# Project Context
## Produto
Billing SaaS brasileiro, multi-tenant, BRL, Asaas único gateway v1. API pública, painel da empresa e portal. Infra inicial sem custo fixo pretendido, sem garantia de disponibilidade.
## Decisões posteriores ao documento original
- Cadastro self-service; sandbox desde signup, produção financeira após KYC. Isolamento de todos os dados por organização e ambiente.
- Billing avulso vinculado a plano; várias assinaturas independentes inclusive mesmo plano; uma invoice por assinatura por emissão.
- Ciclos mensal/trimestral/anual; base futura antecipada e excedente anterior na próxima invoice; medição segue ciclo.
- Teto obrigatório por assinatura apenas para variável; reserva atômica, consumo real acima da reserva registrado, bloqueio de novas autorizações e alerta.
- Ativação após primeiro pagamento confirmado, preservando âncora original. Cancelamento imediato sem estorno automático da base antecipada; faturar consumo pendente.
- Até cinco webhooks por ambiente; replay inclusive sucesso; histórico operacional 90 dias; suspensão temporária por falhas consecutivas e aviso. E-mail da plataforma, sandbox apenas destinatários autorizados.
- Cópia de configuração de plano sandbox para produção, novo ID/versão. Portal magic link.
## Hierarquia e lacunas
O arquivo original está preservado em requirements/source-requirements.md. As decisões posteriores acima refinam o original. Não presumir resolução de divergências: assentos RN-56 versus escopo minutos/unidades; retenção DLQ 30 versus histórico webhook 90; override de teto RN-17; pagamento após ciclo inteiro expirado; regras numéricas de suspensão; viabilidade Asaas. Valores comerciais são hipóteses. RN-21 upgrade proporcional está explicitamente decidido no original, detalhes de execução pendentes.
## Trabalho
Notion: https://app.notion.com/p/43148732494c81c892b6ef1726611749. Backlog inicial 141 tasks; critérios detalhados por task ainda pendentes. GitHub contém código, contratos e ADRs. Não há sincronização automática configurada.
