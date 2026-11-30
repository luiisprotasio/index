# Exemplo: Ciclo de trabalho e feedbacks no ADD

> **Aviso:** Exemplo ilustrativo de uma sessão acompanhada pelo orquestrador, mostrando a troca entre agentes nomeados e os feedbacks entregues ao usuário.

## Cenário

Implementação da exportação em CSV a partir de uma *spec* e de um *plan* já aprovados.

- **Orquestrador (nativo):** *GPT 6 Luna low*
- **`impl-csv` (implementador):** *GPT 6.1 Sol medium*
- **`rev-csv` (revisor):** *GPT 6.1 Terra medium*

---

## Etapa 1 — Execução da Tarefa 1 (Serializador CSV)

**Ação do orquestrador:** envia a Tarefa 1 do plano para `impl-csv`, junto com as convenções de teste do projeto.

**Feedback do orquestrador para você:**
> **Status dos agentes — Tarefa 1:**
> - `impl-csv`: implementou `src/export/csv-serializer.ts` e os testes em `tests/export/csv-serializer.test.ts` (todos passando localmente).
> - `rev-csv`: **reprovou na primeira passagem** — apontou que o escape de *CSV injection* não cobria células iniciadas com `\t` ou `\r` após espaços, nem verificou valores `null` em campos opcionais.
> - **Próximo passo:** devolvi os 2 apontamentos para `impl-csv` corrigir antes de seguir para a Tarefa 2.

---

## Etapa 2 — Ajuste e aprovação da Tarefa 1

**Feedback do orquestrador para você:**
> **Status dos agentes — Tarefa 1 (atualização):**
> - `impl-csv`: ajustou o tratamento de `null` e incluiu testes adicionais para prefixos perigosos; os testes unitários passaram.
> - `rev-csv`: **aprovou** a correção sem novos apontamentos e confirmou que o código permanece enxuto e dentro do escopo.
> - **Próximo passo:** iniciando a Tarefa 2 (serviço de exportação e limite de 10.000 linhas) com `impl-csv`.

---

## Etapa 3 — Conclusão do ciclo

**Feedback final do orquestrador para você:**
> **Resumo do ciclo ADD:**
> - **Tarefas concluídas:** 3/3 do plano.
> - **Desempenho de `impl-csv`:** manteve aderência ao plano e escreveu testes antes da implementação em todas as etapas; precisou de 1 rodada de ajuste na Tarefa 1 e 0 ajustes nas Tarefas 2 e 3.
> - **Desempenho de `rev-csv`:** capturou um caso de borda real de segurança na Tarefa 1 e validou autorização (`403`) e limite (`422`) na Tarefa 3.
> - **Pronto para sua revisão final:** suíte de testes e *typecheck* executados após a última edição.
