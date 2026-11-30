# Spec-Driven Development (SDD) com IA

*Spec-Driven Development* (SDD — desenvolvimento orientado por especificação) é uma prática em que você define e valida **o que** precisa ser construído antes de pedir para o agente de IA escrever código. Em vez de partir direto de um *prompt* (instrução inicial) vago para a implementação, o trabalho é dividido em dois artefatos principais: uma **spec** (especificação) e um **plan** (plano de implementação).

## Por que usar SDD com agentes de IA

Agentes de IA são rápidos para gerar código, mas tendem a preencher lacunas com suposições quando o pedido está aberto demais. Isso costuma gerar retrabalho, mudanças fora de escopo e código difícil de revisar.

O SDD resolve esse problema porque:

- **Reduz ambiguidade antes do código:** decisões de regra de negócio, limites e casos de borda ficam explícitos na *spec*.
- **Organiza o contexto (*context engineering*):** o agente trabalha com um documento enxuto e aprovado, em vez de tentar inferir tudo de uma conversa longa.
- **Facilita a revisão:** é mais rápido corrigir uma especificação ou um plano de 50 linhas do que revisar centenas de linhas de código geradas na direção errada.
- **Permite execução incremental:** com um *plan* bem dividido, cada tarefa pode ser implementada, testada e validada separadamente.

## Spec vs. Plan: qual é a diferença?

| Artefato | Pergunta que responde | Foco |
| :--- | :--- | :--- |
| **Spec** (especificação) | **O quê** e **por quê**? | Problema, objetivo, comportamento esperado, critérios de aceite e o que está fora de escopo. |
| **Plan** (plano) | **Como** e **em que ordem**? | Arquivos afetados, contratos/interfaces, passos de implementação, testes e ordem de execução. |

Separar os dois evita misturar discussão de produto/comportamento com detalhes de implementação. Primeiro você concorda com **o que** o sistema deve fazer; depois define **como** construir.

## Fluxo de trabalho no SDD

Um ciclo típico de SDD com IA segue cinco etapas:

1. **Alinhamento inicial:** descreva o problema, o contexto do projeto e as restrições. Peça ao agente para levantar dúvidas antes de propor solução.
2. **Escrita da spec:** o agente (ou você, em conjunto com ele) registra objetivo, requisitos funcionais, casos de borda, critérios de aceite e itens fora de escopo.
3. **Aprovação da spec:** você revisa e ajusta a especificação. Só avance quando o comportamento esperado estiver claro.
4. **Criação do plan:** a partir da spec aprovada e da leitura do código existente, o agente quebra o trabalho em tarefas pequenas, indicando arquivos, assinaturas e verificações (como testes unitários ou de integração).
5. **Execução e verificação:** o agente executa o plano passo a passo, validando cada entrega com testes e checagens antes de seguir para a próxima.

## Exemplos ilustrativos de Specs e Plans

> **Nota:** Os arquivos abaixo são **exemplos ilustrativos** de um sistema fictício de gestão de tarefas, criados para demonstrar a estrutura de *specs* e *plans*. Eles não representam código ou serviços reais deste repositório.

- **Exemplo 1 — Lembretes de tarefas por e-mail:**
  - Spec: [`exemplos/task-reminders-spec.md`](exemplos/task-reminders-spec.md)
  - Plan: [`exemplos/task-reminders-plan.md`](exemplos/task-reminders-plan.md)
- **Exemplo 2 — Exportação de relatórios em CSV:**
  - Spec: [`exemplos/csv-export-spec.md`](exemplos/csv-export-spec.md)
  - Plan: [`exemplos/csv-export-plan.md`](exemplos/csv-export-plan.md)

### O que observar nos exemplos

- As **specs** não citam detalhes internos desnecessários; elas deixam claros os critérios de aceite e o que **não** faz parte da entrega.
- Os **plans** referenciam caminhos de arquivos, contratos de entrada/saída, casos de teste e ordem das tarefas para que qualquer pessoa (ou agente) consiga executar sem adivinhar decisões.

## Automatizando esse fluxo com a skill `superpowers`

Você não precisa conduzir todas essas etapas manualmente com prompts soltos. A coleção de *skills* **`superpowers`** ([`obra/superpowers`](https://github.com/obra/superpowers)), catalogada em [`materiais/skills/importadas/catalog.md`](../../skills/importadas/catalog.md), automatiza exatamente esse fluxo de SDD dentro de agentes compatíveis:

1. **`brainstorming`**: investiga o contexto do projeto, faz perguntas para fechar lacunas e gera o documento de design/*spec* para sua aprovação antes de qualquer código.
2. **`writing-plans`**: transforma a *spec* aprovada em um plano de implementação estruturado, dividido em tarefas pequenas, testáveis e com arquivos bem definidos.
3. **`executing-plans` ou `subagent-driven-development`**: executa o plano aprovado tarefa por tarefa (podendo isolar mudanças com `using-git-worktrees`, seguir *Test-Driven Development* com `test-driven-development` e validar evidências com `verification-before-completion`).

Para instalar as *skills* do `superpowers`, consulte as instruções em [`materiais/skills/importadas/catalog.md`](../../skills/importadas/catalog.md#obrasuperpowers).
