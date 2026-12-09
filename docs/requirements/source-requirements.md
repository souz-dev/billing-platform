# Requisitos — Plataforma de Billing (SaaS)

Dec 8, 2026 · @Hiago Souza

## 1. Visão e escopo

A plataforma permite que empresas cadastrem clientes, definam planos e cobrem por assinatura ou por uso, via Pix e cartão de crédito. Sistemas externos integram por API e recebem o status das cobranças por webhook.

- **Objetivo:** eliminar cobrança manual e dar visibilidade do status de cada fatura à empresa, ao cliente final e ao sistema integrado.
- **Usuários:** empresas (tenants) que usam o SaaS, os clientes dessas empresas e os sistemas integradores.
- **Canais:** API REST pública, painel web da empresa e portal do cliente.
- **Gateway inicial:** Asaas (Pix, cartão e assinaturas), atrás de uma camada de adaptador para permitir trocar de gateway.

## 2. Atores e permissões

| Ator | Descrição | Acesso |
| --- | --- | --- |
| Admin da empresa | Gerencia usuários, planos, chaves de API e webhooks | Painel completo da empresa |
| Operador financeiro | Cadastra clientes, cria cobranças e consulta status | Painel, sem gestão de chaves |
| Cliente final | Consulta faturas, paga e baixa segunda via | Portal do cliente, somente os próprios dados |
| Sistema integrador | Envia billings e eventos de uso; recebe webhooks | API key por empresa |
| Suporte interno | Reprocessa a DLQ e consulta logs | Painel interno, com auditoria de ações |

## 3. Requisitos funcionais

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

## 4. Regras de negócio

Cada regra tem um ID estável para ser citado em testes, código e discussões. Onde a regra depende de uma decisão ainda aberta, o padrão proposto está marcado e a questão está na seção 6.

### 4.1 Billing (criação e ciclo de vida)

- **RN-01** Todo `POST /billings` exige `Idempotency-Key`. Mesma chave com mesmo corpo devolve o billing existente. Mesma chave com corpo diferente devolve erro 422.
- **RN-02** O billing precisa referenciar um cliente existente e um plano ativo. Caso contrário, a API devolve 422 e não cria nada.
- **RN-03** O status segue a ordem `queued → invoice_created → pending_payment → paid`, com saídas para `failed` e `cancelled`. Pago não volta a pendente, e cancelado é estado final.
- **RN-04** O vencimento é de 3 dias após a emissão, salvo se o plano definir outro prazo entre 1 e 30 dias.
- **RN-05** O valor da fatura é calculado na emissão, com a versão vigente do plano. Alterações de preço não mudam faturas já emitidas.

### 4.2 Pagamento

- **RN-06** Métodos na v1: Pix (QR Code com o mesmo vencimento da fatura) e cartão de crédito, à vista. O parcelamento fica para a v2. Boleto fica fora da v1.
- **RN-07** Cada fatura tem no máximo uma cobrança ativa no gateway. Uma nova cobrança só é criada depois que a anterior falhou, expirou ou foi cancelada.
- **RN-08** A baixa só acontece por evento de pagamento recebido do gateway. A resposta da criação da cobrança nunca marca a fatura como paga.
- **RN-09** Pagamento recebido após o vencimento é aceito e marcado como "pago em atraso".
- **RN-10** Falha no cartão gera até 3 tentativas automáticas, com intervalo de 24 horas. Depois da terceira, a fatura vai para `failed` e a empresa é avisada. Pix não tem nova tentativa: o QR Code expira no vencimento.

### 4.3 Uso e tarifação (minutos e quantidade)

- **RN-11** Um evento de uso exige `account_code`, métrica (`minutes` ou `units`), quantidade maior que zero, data de ocorrência e `idempotency_key`. Evento com chave repetida é ignorado.
- **RN-12** Eventos com data de ocorrência até 35 dias antes são aceitos e entram no ciclo correspondente. Eventos mais antigos são rejeitados.
- **RN-13** A duração em minutos é somada em segundos por cliente e métrica. A fatura cobra o total arredondado para cima ao minuto inteiro, uma vez por ciclo.
- **RN-14** O plano define uma franquia incluída e faixas de excedente progressivas: cada faixa cobra apenas a parte do consumo que cai nela. O modo por volume, em que a faixa atingida vale para todo o consumo, é opcional por plano.
- **RN-15** Uso recebido depois da emissão da fatura entra como ajuste no ciclo seguinte, sem alterar a fatura emitida.
- **RN-16** (v2) Em plano pré-pago, o uso consome saldo. Quando o saldo acaba, o comportamento segue a configuração do plano: bloquear novos eventos ou cobrar excedente (padrão proposto: cobrar excedente).
- **RN-17** O teto mensal de gasto alerta em 80% e bloqueia novos eventos de uso em 100%, salvo se a empresa autorizar a continuidade.

### 4.4 Clientes e planos

- **RN-18** O `account_code` é único dentro de cada empresa. Duas empresas podem usar o mesmo código sem conflito.
- **RN-19** Cliente com fatura aberta não pode ser excluído, apenas inativado. Cliente inativo não recebe novos billings.
- **RN-20** Plano publicado não é editado. Qualquer mudança cria uma nova versão.
- **RN-21** Upgrade vale imediatamente, com cobrança proporcional: diferença de preço × dias restantes ÷ dias do ciclo, em fatura avulsa. Downgrade vale no próximo ciclo.

### 4.5 Webhooks de saída e DLQ

- **RN-22** Toda mudança de status de billing gera um evento `billing.<status>` com ID único. O evento é gravado antes de qualquer envio.
- **RN-23** Cada envio é assinado com HMAC-SHA256 usando o segredo da empresa. A assinatura cobre o timestamp e o corpo.
- **RN-24** A entrega só conta como bem-sucedida com resposta 2xx em até 10 segundos.
- **RN-25** Após falha, o sistema tenta até 8 vezes com backoff exponencial, em até 24 horas. Resposta 4xx, exceto 429, não é retentada.
- **RN-26** Evento que esgota as tentativas, ou recebe 4xx permanente, vai para a DLQ com o payload completo e dispara alerta.
- **RN-27** A entrega é pelo menos uma vez. O receptor deve deduplicar pelo ID do evento. Não há garantia de ordem entre eventos, por isso cada payload traz o status atual e a data de ocorrência.
- **RN-28** Eventos na DLQ ficam disponíveis por 30 dias. O replay manual reenvia o mesmo ID de evento.

### 4.6 Split na cobrança

- **RN-29** Toda cobrança de cliente final, avulsa ou de assinatura, é dividida no gateway no momento da criação. A parte da empresa vai para a subconta dela, e a taxa da plataforma vai para a conta da plataforma.
- **RN-30** A empresa só recebe cobranças se a subconta estiver aprovada. O cadastro exige CNPJ e dados bancários (complementa RF-01).
- **RN-31** A taxa do gateway é descontada da parte da empresa, em qualquer método de pagamento.
- **RN-32** A taxa da plataforma é um percentual sobre o valor bruto da cobrança. Hipótese a validar em piloto: 1,2% no Starter, 0,9% no Pro e negociada no Enterprise, por empresa.
- **RN-33** Estorno e chargeback são debitados da parte da empresa. A taxa da plataforma não é devolvida em estorno (padrão proposto, a confirmar).
- **RN-34** A plataforma não retém valores. O prazo de liberação na subconta segue as regras do gateway.

### 4.7 Bloqueio e acesso

- **RN-35** Fatura vencida não bloqueia o cliente antes do fim do período de tolerância do plano. O padrão proposto é 5 dias após o vencimento.
- **RN-36** Ao fim da tolerância, o sistema envia `billing.overdue`. A decisão de bloquear o acesso é do sistema integrado, não do SaaS.
- **RN-37** Ao receber o pagamento de uma fatura vencida, o sistema envia `billing.paid`, e o integrado libera o acesso.
- **RN-38** A consulta de acesso (`GET /accounts/{account_code}/access`) retorna se a conta está ativa, o motivo e o saldo. O integrado pode consultar em tempo real ou usar cache.
- **RN-39** Na v1, se a API do SaaS estiver indisponível, o integrado libera o acesso com o último status em cache (fail-open). O padrão proposto é esse, a confirmar no contrato.
- **RN-40** Os eventos de bloqueio e liberação seguem as mesmas regras de entrega das RN-22 a RN-28: pelo menos uma vez, com deduplicação pelo ID do evento.

### 4.8 Retenção de dados

Padrão de mercado, adotado sem parecer jurídico. Recomenda-se revisão antes do lançamento.

- **RN-41** Faturas, registros fiscais, movimentos financeiros e logs de auditoria são mantidos por 5 anos a partir da emissão.
- **RN-42** Dados cadastrais vinculados a faturas seguem o prazo fiscal da RN-41. Os demais dados pessoais do cliente final são eliminados ao término da relação comercial, salvo obrigação legal.
- **RN-43** Pedido de exclusão do titular elimina ou anonimiza os dados pessoais sem obrigação legal de guarda. A resposta segue o prazo da LGPD para atender o titular.
- **RN-44** Logs técnicos, como webhooks e filas, são mantidos por 30 dias. A DLQ segue a RN-28.
- **RN-45** A plataforma não armazena dados de cartão.

### 4.9 Planos da plataforma

Valores em hipótese, a validar em piloto. Estes planos são o que a empresa paga ao SaaS, separados dos planos que a empresa cria para os seus clientes finais.

- **RN-46** Cada empresa contrata um plano da plataforma: Starter (R$ 149/mês, até R$ 10 mil/mês de volume), Pro (R$ 299/mês, até R$ 100 mil/mês) ou Enterprise (sob consulta).
- **RN-47** A mensalidade do plano é cobrada pela plataforma, além da taxa percentual da RN-32.
- **RN-48** Cada cobrança paga ao menos R$ 0,50 de taxa da plataforma, para cobrir o custo fixo de tickets pequenos.
- **RN-49** Quando o volume ultrapassa o limite do plano, a empresa passa para o plano seguinte a partir do ciclo seguinte.

### 4.10 Recorrência e métodos de pagamento

Decisões de engenharia para a v1, revisáveis após os pilotos.

- **RN-50** Assinaturas são cobradas por Pix Automático, com autorização única do cliente. Sem autorização, cada ciclo vira um Pix avulso enviado por link.
- **RN-51** A retentativa do Pix Automático fica habilitada no gateway. Sem ela, a falha volta e a cobrança precisa seguir por outro meio.
- **RN-52** Cartão recorrente usa token do gateway, sem armazenar dados do cartão (RN-45). Pode ser oferecido como alternativa ao Pix Automático.
- **RN-53** Cobranças avulsas aceitam Pix e cartão à vista. O parcelamento fica para a v2.

### 4.11 Tipos de métrica

- **RN-54** Cada plano escolhe a métrica cobrada: minutos, unidades ou ambas.
- **RN-55** Unidade é consumo: eventos somados no ciclo, como chamadas de API ou registros processados (RN-11).
- **RN-56** Assento é estoque: a cobrança usa o pico de clientes ativos em qualquer dia do ciclo, medido diariamente. Serve para usuários ou licenças.
- **RN-57** Unidades e assentos seguem a franquia e as faixas de excedente da RN-14.

### 4.12 Exemplo de planos do cliente final

Exemplo de referência. Cada empresa define os valores do próprio negócio.

| Plano | Mensalidade | Franquia | Excedente por minuto | Vencimento | Métodos |
| --- | --- | --- | --- | --- | --- |
| Básico | R$ 99 | 300 min | R$ 0,30 nos primeiros 700 min extras; R$ 0,20 acima | 3 dias | Pix Automático ou cartão recorrente |
| Profissional | R$ 249 | 1.000 min | R$ 0,25 nos primeiros 2.000 min extras; R$ 0,18 acima | 5 dias | Pix Automático ou cartão recorrente |
| Corporativo | R$ 599 | 5.000 min | R$ 0,15 | 10 dias | Pix Automático ou cartão recorrente |

**Cálculo de referência (Básico):** 1.450 min usados geram R$ 99 de mensalidade, mais R$ 210 pelos 700 primeiros minutos extras e R$ 90 pelos 450 seguintes. Total: R$ 399.

## 5. Requisitos não funcionais

As metas abaixo são propostas iniciais e devem ser validadas com um teste de carga antes do lançamento.

| ID | Categoria | Requisito | Meta |
| --- | --- | --- | --- |
| RNF-01 | Desempenho | `POST /billings` responde sem chamar o gateway de forma síncrona | p95 ≤ 300 ms em POST /billings e POST /usage; p95 ≤ 100 ms em GET /access, que decide o bloqueio; p80 ≤ 1 s em painéis e relatórios |
| RNF-02 | Desempenho | Ingestão de eventos de uso sem perda sob carga | 500 eventos/s por instância |
| RNF-03 | Disponibilidade | API e recebimento de webhooks de entrada | 99,9% por mês |
| RNF-04 | Durabilidade | Billing aceito (202) não pode se perder | Postgres como fonte da verdade; Redis com persistência AOF |
| RNF-05 | Consistência | Operações de cobrança idempotentes | Zero cobranças duplicadas |
| RNF-06 | Segurança | Transporte e credenciais | TLS 1.2 ou superior; chaves de API armazenadas apenas como hash |
| RNF-07 | Segurança | Isolamento entre empresas | Toda rota filtra por empresa; testes de autorização em cada endpoint |
| RNF-08 | Conformidade | Dados pessoais e de pagamento (LGPD) | Dados de cartão nunca são armazenados: a tokenização fica no gateway |
| RNF-09 | Observabilidade | Logs, métricas e alertas | Logs com `account_code` e `billing_id`; alerta quando a DLQ tiver item por mais de 5 min |
| RNF-10 | Escalabilidade | API e workers | Sem estado local; escala horizontal |
| RNF-11 | Auditoria | Mudanças de status e ações administrativas | Registro imutável com ator e data; retenção de 5 anos (RN-41, a validar com o jurídico) |
| RNF-12 | Recuperação | Backup e restauração | RPO ≤ 5 min; RTO ≤ 1 h |
| RNF-13 | Manutenibilidade | Troca de gateway | Adaptador isolado; cobertura de testes ≥ 80% nas regras de cobrança |
| RNF-14 | Localização | Moeda e fuso | BRL na v1; datas em America/Sao\_Paulo |

## 6. Premissas, fora de escopo e questões em aberto

### 6.1 Premissas

- Decidido: o Asaas é o único gateway da v1, com Pix, cartão e split em todas as cobranças, em BRL. O AbacatePay fica como alternativa para Pix em uma versão futura.
- Clientes finais são pessoas físicas ou jurídicas brasileiras.
- Os sistemas integradores conseguem receber POST de webhook em uma URL HTTPS pública.

### 6.2 Fora de escopo da v1

- Emissão de NF-e ou NFS-e.
- Boleto bancário.
- Multimoeda.
- Repasse manual de valores fora do gateway.
- Aplicativo mobile.

### 6.3 Questões em aberto

Cada item precisa de decisão antes da modelagem final. O padrão proposto está entre parênteses.

- **Métrica:** minutos e quantidade. Cada plano escolhe quais métricas cobra, com franquia e tarifa próprias. Decidido (RN-11, RN-13).
- **Modelo da v1:** híbrido, decidido. Mensalidade, franquia incluída e excedente cobrado no fechamento do ciclo. Pré-pago fica para a v2.
- **Excedente no pré-pago:** adiado para a v2, junto com o pré-pago.
- **Upgrade de plano:** imediato, com cobrança proporcional ao período restante. Downgrade no próximo ciclo. Decidido (RN-21).
- **Cartão recusado:** a regra atual (RN-10) é uma tentativa a cada 24 horas, até três. Decidido: uma tentativa a cada 24 horas, até três (RN-10).
- **Retenção de auditoria e de dados pessoais:** padrão adotado (RN-41 a RN-44), a validar com o jurídico.

### 6.4 Decisões finais da v1

- **Gateway:** Asaas, único gateway. Pix, cartão à vista, Pix Automático e cartão recorrente. Parcelamento fica para a v2.
- **Métrica:** minutos e quantidade. Modelo híbrido, com mensalidade, franquia e excedente cobrado no fechamento (RN-14).
- **Split:** em todas as cobranças. A taxa do gateway é descontada da parte da empresa (RN-31).
- **Upgrade:** imediato, com cobrança proporcional. Downgrade no próximo ciclo (RN-21).
- **Pré-pago:** fica para a v2 (RN-16).
- **Retenção de dados:** padrão de mercado (RN-41 a RN-45).
- **Planos da plataforma:** Starter, Pro e Enterprise (RN-46). A taxa percentual vale a partir da RN-32.
- **Planos do cliente final:** a empresa configura mensalidade, franquia, faixas e vencimento. O exemplo de referência fica no próximo passo.
- **Onboarding:** a empresa só cria cobranças com subconta aprovada no Asaas (RN-30).
- **Falha de split:** a cobrança não é criada, e a fatura fica em aberto para nova tentativa.
- **Subconta bloqueada:** novos billings da empresa são recusados até a regularização.
- **Saldo negativo por estorno:** o valor é descontado do próximo repasse da subconta.
- **Teto de gasto (RF-17):** sobe para prioridade M, porque a RN-17 depende dele.
- **Metas de desempenho (RNF-01 e RNF-02):** decididas: p95 e p80 conforme a RNF-01 e 500 eventos por segundo por instância (RNF-02). Validação por teste de carga antes do lançamento.
