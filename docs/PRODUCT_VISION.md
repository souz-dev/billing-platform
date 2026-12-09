# Product Vision

A plataforma permite que empresas cadastrem clientes, definam planos e cobrem por assinatura ou por uso, via Pix e cartão de crédito. Sistemas externos integram por API e recebem o status das cobranças por webhook.

- **Objetivo:** eliminar cobrança manual e dar visibilidade do status de cada fatura à empresa, ao cliente final e ao sistema integrado.
- **Usuários:** empresas (tenants) que usam o SaaS, os clientes dessas empresas e os sistemas integradores.
- **Canais:** API REST pública, painel web da empresa e portal do cliente.
- **Gateway inicial:** Asaas (Pix, cartão e assinaturas), atrás de uma camada de adaptador para permitir trocar de gateway.

## Atores
| Ator | Descrição | Acesso |
| --- | --- | --- |
| Admin da empresa | Gerencia usuários, planos, chaves de API e webhooks | Painel completo da empresa |
| Operador financeiro | Cadastra clientes, cria cobranças e consulta status | Painel, sem gestão de chaves |
| Cliente final | Consulta faturas, paga e baixa segunda via | Portal do cliente, somente os próprios dados |
| Sistema integrador | Envia billings e eventos de uso; recebe webhooks | API key por empresa |
| Suporte interno | Reprocessa a DLQ e consulta logs | Painel interno, com auditoria de ações |

## Limites v1
- Emissão de NF-e ou NFS-e.
- Boleto bancário.
- Multimoeda.
- Repasse manual de valores fora do gateway.
- Aplicativo mobile.
- Pré-pago e parcelamento adiados para v2.
