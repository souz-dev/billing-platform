# Non-functional Requirements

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

Metas não equivalem a SLA comprovado. VM gratuita não garante RNF-03/RNF-12; medir e documentar limitações.
