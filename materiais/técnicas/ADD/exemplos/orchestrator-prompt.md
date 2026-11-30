# Exemplo: Prompt inicial para o Orquestrador (ADD + SDD + Skills)

> **Aviso:** Exemplo ilustrativo de como instruir o agente nativo (orquestrador) a coordenar um implementador e um revisor nomeados, combinando SDD e skills.

## Prompt enviado ao Orquestrador

```text
Você é o orquestrador (modelo rápido, ex: GPT 6 Luna low).
Sua função é coordenar a implementação do plano em `docs/plans/csv-export-plan.md`,
seguindo a spec em `docs/specs/csv-export-spec.md`.

Crie e nomeie dois agentes para este ciclo:
1. `impl-csv` (implementador, modelo mais forte, ex: GPT 6.1 Sol medium):
   - Deve seguir o plano tarefa por tarefa usando TDD (`test-driven-development`).
   - Não deve alterar arquivos fora do escopo do plano.
2. `rev-csv` (revisor, modelo mediano, ex: GPT 6.1 Terra medium):
   - Deve revisar cada entrega de `impl-csv` contra a spec e o diff gerado,
     aplicando critérios de revisão de código (`ponytail-review` ou `code-review-skill`).

Como orquestrador:
- Envie a `impl-csv` apenas o contexto necessário de cada tarefa.
- Só dê uma tarefa como concluída após aprovação de `rev-csv` e confirmação dos testes.
- A cada marco, me dê um feedback curto sobre o desempenho e o status de `impl-csv` e `rev-csv`
  (o que avançou, se houve retrabalho e o que falta).
```

## Por que esse prompt funciona bem

- **Papéis e limites explícitos:** o orquestrador não tenta codar no lugar do implementador, e o revisor não reescreve o plano.
- **Contrato compartilhado (SDD):** `impl-csv` e `rev-csv` olham para a mesma *spec* e o mesmo *plan*.
- **Visibilidade sem ruído:** você acompanha o progresso pelos feedbacks do orquestrador, sem precisar gerenciar cada subagente manualmente.
