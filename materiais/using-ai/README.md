# Usando IA: LLMs, escolha de modelos e níveis de *effort*

Entender como funcionam os modelos de IA e como escolher a configuração certa para cada tarefa evita gastar tempo e dinheiro à toa — e reduz respostas ruins por escolha inadequada de ferramenta.

## O que é uma LLM (na prática)

**LLM** (*Large Language Model* — modelo de linguagem de grande porte) é um modelo treinado para interpretar e gerar texto, código e chamadas de ferramentas a partir do contexto que recebe.

Vale separar dois conceitos que muita gente mistura:

- **Modelo:** é o "motor" que processa o contexto e gera a resposta (por exemplo, modelos focados em velocidade ou modelos focados em raciocínio profundo).
- **Ferramenta / Cliente:** é o aplicativo (CLI ou IDE) que conversa com o modelo, lê arquivos, executa comandos e aplica edições no projeto — como visto em [`materiais/basics.md`](../basics.md).

Trocar de modelo muda a capacidade de raciocínio, a velocidade e o custo; trocar de ferramenta muda o fluxo de trabalho, as permissões e as integrações disponíveis.

## Como escolher qual modelo usar

Não existe "um modelo melhor para tudo". A escolha costuma equilibrar **três eixos**:

1. **Capacidade:** quão bem o modelo resolve lógica complexa, entende código grande e segue restrições sem inventar passos.
2. **Latência (velocidade):** quanto tempo leva para responder. Em tarefas interativas ou de coordenação, esperar muito quebra o ritmo.
3. **Custo:** quanto custa cada requisição (cobrado por *tokens* de entrada e saída).

Além desses três eixos, observe dois pontos técnicos importantes:

- **Janela de contexto (*context window*):** é o limite de informação (em *tokens*, que são fragmentos de palavras ou símbolos) que o modelo consegue carregar de uma vez. Uma janela maior permite enviar mais arquivos, mas encher o contexto com conteúdo irrelevante ainda piora a precisão.
- **Uso de ferramentas (*tool calling*):** em fluxos agênticos, o modelo precisa saber chamar ferramentas (ler arquivos, rodar buscas, executar testes) de forma confiável, não apenas gerar texto bonito.

### Comparando modelos com o BenchLM

Para não depender apenas de anúncios de lançamento ou opinião solta, uma referência útil é o **[BenchLM](https://benchlm.ai)**.

O **BenchLM** é um agregador independente de *benchmarks* (testes padronizados que medem o desempenho de modelos em tarefas específicas). Na plataforma você consegue:

- Comparar modelos em categorias separadas — como **programação (*coding*)**, **raciocínio (*reasoning*)**, **tarefas agênticas**, matemática e multimodalidade;
- Conferir **preço de API** e **janela de contexto** lado a lado;
- Acessar a **fonte original** de cada pontuação para verificar como o teste foi feito.

**Como usar benchmarks sem cair em armadilhas:**

- **Filtre pelo seu caso de uso:** um modelo ótimo em escrita criativa pode não ser o melhor em *coding* ou uso agêntico de ferramentas.
- **Compare custo-benefício, não só o 1º lugar:** muitas vezes o modelo intermediário entrega 95% da qualidade pela metade do tempo ou do custo.
- **Valide no seu próprio código:** *benchmark* serve para filtrar candidatos; o critério final é como o modelo performa nos arquivos e testes reais do seu projeto.

## O que muda cada nível de *effort*

Vários modelos modernos permitem ajustar o **nível de *effort*** (*reasoning effort* — esforço de raciocínio). Esse parâmetro controla quantos *tokens* internos de raciocínio o modelo pode gastar "pensando" antes de produzir a resposta final.

| Nível de *effort* | Comportamento | Quando usar | Custo e velocidade |
| :--- | :--- | :--- | :--- |
| **`low`** (baixo) | Responde quase direto, com pouco raciocínio intermediário. | Tarefas simples, resumos, triagem, renomeações, ou coordenação de outros agentes (orquestração). | Mais rápido e mais barato. |
| **`medium`** (médio) | Analisa alternativas, verifica restrições e mantém bom ritmo. | Maioria das tarefas do dia a dia: implementar *features* a partir de um plano, escrever testes, revisar código. | Equilíbrio entre qualidade, tempo e custo. |
| **`high`** (alto) | Explora hipóteses com profundidade antes de responder ou editar. | Bugs difíceis de reproduzir, decisões de arquitetura, refatorações arriscadas ou problemas em que `medium` travou. | Mais lento e mais caro (pode gerar espera desnecessária em tarefas simples). |

> **Regra prática:** Comece pelo nível **`medium`** para desenvolvimento comum. Desça para **`low`** em tarefas mecânicas ou de orquestração, e suba para **`high`** quando o problema exigir investigação profunda.

Essa divisão combina diretamente com a prática de [**Agent-Driven Development (ADD)**](../técnicas/ADD/README.md): em vez de rodar tudo no nível máximo, você pode usar um orquestrador leve em `low`, um implementador forte em `medium` (ou `high` em casos críticos) e um revisor equilibrado.

## Boas práticas rápidas ao trabalhar com LLMs

- **Tokens de pensamento também custam e levam tempo:** pedir raciocínio máximo para corrigir um texto ou gerar um boilerplate simples só atrasa sua entrega.
- **Contexto limpo ganha de modelo caro:** um modelo mediano com *spec* clara ([SDD](../técnicas/SDD/README.md)) e arquivos certos costuma errar menos do que um modelo de ponta recebendo um pedido vago.
- **Sempre verifique fatos e código:** LLMs podem errar ou preencher lacunas com suposições plausíveis. Rode testes, *typecheck* e revise o *diff* antes de aceitar mudanças.

## Para consultar

- [BenchLM — agregador independente de benchmarks de LLMs](https://benchlm.ai)
- [Conceitos básicos de desenvolvimento com IA](../basics.md)
- [Spec-Driven Development (SDD)](../técnicas/SDD/README.md)
- [Agent-Driven Development (ADD)](../técnicas/ADD/README.md)
- [Lista de modelos que eu(Luis) gosto](./models.md)
