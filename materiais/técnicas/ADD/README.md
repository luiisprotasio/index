# Agent-Driven Development (ADD)

*Agent-Driven Development* (ADD — desenvolvimento orientado por agentes) é uma abordagem em que você atua coordenando uma pequena equipe de agentes especializados, em vez de concentrar descoberta, implementação e revisão em uma única conversa e em um único modelo.

Cada agente recebe um **papel claro**, um **contexto enxuto** e um **modelo adequado à complexidade da tarefa**. Isso reduz a degradação de contexto em tarefas longas, melhora a qualidade da revisão (porque quem revisa não é o mesmo agente que escreveu o código) e equilibra custo e velocidade.

## Estrutura clássica de papéis e modelos

Uma configuração clássica e equilibrada no ADD divide o trabalho em três papéis:

| Papel | Onde roda | Perfil de modelo (exemplo ilustrativo) | Responsabilidade principal |
| :--- | :--- | :--- | :--- |
| **Orquestrador** | Agente nativo / principal | Modelo rápido e leve (ex.: *GPT 6 Luna low*) | Entender o pedido, delegar tarefas, acompanhar o estado dos agentes e consolidar feedbacks para você. |
| **Implementador** | Subagente dedicado | Modelo mais forte (ex.: *GPT 6.1 Sol medium*) | Escrever código, criar ou atualizar testes e resolver problemas técnicos com foco no escopo recebido. |
| **Revisor** | Subagente dedicado | Modelo mediano (ex.: *GPT 6.1 Terra medium*) | Auditar o *diff* (alterações feitas), conferir aderência aos requisitos e apontar bugs ou excessos antes da conclusão. |

> **Nota sobre os modelos:** Os nomes de modelos acima são **exemplos ilustrativos** para representar a proporção entre capacidade, latência e custo (rápido para coordenar, forte para construir, equilibrado para revisar). Ajuste conforme os modelos disponíveis na sua ferramenta.

### Por que separar os modelos assim?

- **Orquestrador em modelo rápido:** coordenar, resumir status e rotear mensagens exige baixa latência e pouca geração de código. Um modelo leve mantém o ciclo ágil e econômico.
- **Implementador em modelo forte:** escrever código limpo, lidar com casos de borda e tomar decisões técnicas locais exige maior capacidade de raciocínio.
- **Revisor em modelo mediano:** revisar um *diff* delimitado contra critérios claros é uma tarefa mais focada do que criar do zero; um modelo intermediário costuma ser suficiente para pegar falhas de lógica, segurança e escopo.

## Nomeação de agentes e feedbacks do orquestrador

No ADD, você pode **nomear os agentes** de acordo com a tarefa ou o módulo em que estão atuando (por exemplo: `impl-auth`, `rev-auth`, `impl-export`, `rev-api`). Nomear os agentes traz dois benefícios práticos:

1. **Rastreabilidade:** fica imediato saber quem produziu cada mudança e quem levantou cada apontamento.
2. **Direcionamento:** quando há mais de uma frente em paralelo, você consegue pedir ajustes específicos citando o agente pelo nome.

O **orquestrador** funciona como seu ponto único de contato: em vez de você ler todos os logs intermediários de cada subagente, ele acompanha a execução e **devolve feedbacks sobre os agentes** — informando o que cada um já entregou, onde algum agente travou, quais correções o revisor pediu ao implementador e se o resultado está pronto para sua validação final.

## Fluxo de trabalho típico no ADD

1. **Definição da equipe e do objetivo:** você informa ao orquestrador a tarefa, as restrições e (se desejar) os nomes e papéis dos agentes.
2. **Delegação ao implementador:** o orquestrador envia ao implementador apenas o contexto necessário (arquivos relevantes, critérios e restrições).
3. **Revisão independente:** ao concluir, o implementador entrega o resultado; o orquestrador aciona o revisor para checar lógica, testes e aderência ao pedido.
4. **Ciclo de ajuste:** se o revisor encontrar problemas, o implementador corrige os pontos listados antes de finalizar.
5. **Feedback consolidado:** o orquestrador apresenta a você um resumo do que foi feito, dos testes executados e do comportamento de cada agente no ciclo.

## Combinando ADD com SDD e Skills

O ADD fica ainda mais previsível quando combinado com **Spec-Driven Development (SDD)** e **Skills**:

- **SDD define o contrato antes da delegação:** em vez de o orquestrador passar um pedido solto para o implementador, você usa o fluxo de [`materiais/técnicas/SDD/README.md`](../SDD/README.md) para aprovar uma *spec* e um *plan*. Assim, o implementador sabe exatamente o que construir e o revisor tem critérios objetivos para aprovar ou reprovar.
- **Skills padronizam o comportamento de cada papel:** você pode acoplar *skills* específicas a cada agente — por exemplo, `test-driven-development` para o implementador, `ponytail-review` ou `code-review-skill` para o revisor, e `subagent-driven-development` ou `dispatching-parallel-agents` para o orquestrador. Consulte opções em [`materiais/skills/importadas/catalog.md`](../../skills/importadas/catalog.md).

Na prática, os três conceitos se complementam:

- **SDD** responde *o quê* e *em que ordem* construir (*spec* + *plan*).
- **Skills** definem *quais boas práticas e passos* cada agente deve seguir.
- **ADD** organiza *quem* executa cada parte, em *qual modelo* e com *qual ciclo de revisão e feedback*.

## Exemplos ilustrativos

> **Nota:** Os arquivos abaixo são **exemplos ilustrativos** para mostrar como estruturar prompts de orquestração e acompanhar feedbacks em um fluxo de ADD. Eles não representam execuções reais deste repositório.

- **Prompt inicial de orquestração (ADD + SDD + Skills):** [`exemplos/orchestrator-prompt.md`](exemplos/orchestrator-prompt.md)
- **Simulação de ciclo com agentes nomeados e feedbacks:** [`exemplos/add-workflow-session.md`](exemplos/add-workflow-session.md)
