# Functional Requirements

Prioridade: **M** = obrigatório na v1; **S** = desejável na v1.

| ID | Módulo | Requisito | Prioridade |
| --- | --- | --- | --- |
| RF-01 | Empresa | Cadastrar empresa com CNPJ, dados fiscais, subconta aprovada no Asaas (KYC) e gerar chave de API e segredo de webhook | M |
| RF-02 | Empresa | Gerenciar usuários da empresa com papéis (admin, operador) | M |
| RF-03 | Empresa | Rotacionar chave de API e segredo de webhook sem derrubar a integração | S |
| RF-04 | Clientes | Cadastrar cliente com `account_code` único na empresa, dados de contato e documento | M |
| RF-05 | Clientes | Inativar cliente e listar seu histórico de faturas | M |
| RF-06 | Planos | Criar plano com preço, periodicidade, prazo de vencimento e tarifação (fixa, faixas ou franquia + excedente) | M |
| RF-07 | Planos | Versionar plano: alterações criam nova versão, sem afetar faturas emitidas | M |
| RF-08 | Billing | Receber `POST /billings` com `account_code`, código do plano e `Idempotency-Key` | M |
| RF-09 | Billing | Consultar billing e seu status por ID e por `account_code` | M |
| RF-10 | Billing | Cancelar billing antes do pagamento | M |
| RF-11 | Faturas | Emitir fatura a partir do billing, com valor, vencimento e itens | M |
| RF-12 | Faturas | Gerar cobrança Pix (QR Code) ou cartão de crédito no gateway | M |
| RF-13 | Faturas | Refletir baixa de pagamento, falha e vencimento a partir dos webhooks do gateway | M |
| RF-14 | Uso | Receber eventos de uso (minutos ou unidades) em lote e por evento, com chave de idempotência | M |
| RF-15 | Uso | Calcular o consumo do ciclo e gerar os itens de fatura a partir das regras de tarifação | M |
| RF-16 | Uso | Exibir consumo acumulado e previsão de fatura ao cliente e à empresa | S |
| RF-17 | Uso | Definir teto de gasto mensal e alertar em 80% e 100% | S |
| RF-18 | Webhooks | Enviar eventos de status de billing para a URL da empresa, assinados e com retentativas | M |
| RF-19 | Webhooks | Listar entregas e reenviar um evento manualmente | M |
| RF-20 | DLQ | Registrar eventos que esgotaram as tentativas, com alerta e opção de replay | M |
| RF-21 | Portal | Cliente final visualiza e paga faturas, e baixa segunda via em PDF | M |
| RF-22 | Painel | Painel com lista de faturas, filtros por status e exportação CSV | S |
| RF-23 | Auditoria | Registrar cada mudança de status e ação administrativa, com ator e data | M |

## Refinamentos
RF-17 passa a M. Aplicar decisões posteriores de PROJECT_CONTEXT.md. O painel web necessita decomposição explícita em tasks antes da entrega.
