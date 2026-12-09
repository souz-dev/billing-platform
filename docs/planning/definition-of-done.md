# Definition of Done
- [ ] Plano e escopo aprovados; dependências verificadas.
- [ ] Critérios de aceite específicos demonstrados.
- [ ] Unit/integration/E2E conforme risco; concorrência e falhas quando aplicáveis.
- [ ] Isolamento tenant/env, idempotência e consistência financeira validados.
- [ ] Contratos, migrations e documentação atualizados quando pertinentes.
- [ ] Sem segredos ou dados sensíveis em logs.
- [ ] Lint, typecheck, build e CI executados com evidências.
- [ ] Revisão humana; atualizar Notion com PR, resultados e pendências.
Não marcar Done com falhas não resolvidas.

# Definition of Ready
Uma task só vai para Ready quando (ADR 0005):
- [ ] Plano técnico `docs/implementation-plans/BIL-XXX.md` aprovado por Hiago.
- [ ] Todas as tasks em "Depends On" estão Done.
- [ ] Decisões abertas que afetam a task estão resolvidas ou explicitamente fora do escopo.
Enquanto o plano é elaborado ou revisado, a task fica em Planning.
