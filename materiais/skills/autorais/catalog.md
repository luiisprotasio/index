# Skills autorais

Este é um catálogo de Skills incremental, separado por área de aplicação e pacote de skills pertencente.

Sem mais delongas, ás skills:

## Scrum e facilitação

### [`UFMGInformaticaJr/scrum-master`](https://github.com/UFMGInformaticaJr/scrum-master)

Grupo autoral de skills voltado ao trabalho de Scrum Master.

#### `writing-cards`

Skill que auxilia na criação de cards a partir de conteúdo de qualquer tipo.
Tem um documento de escopo, notas de reunião, ou até mesmo um documento de texto informal, contedo qualquer tipo de especificação do projeto? Esta skill transforma conteúdo solto em cards organizados e padronizados, além de automatizar o upload para o GitHub no formato de issues.

Inputs necessários: 
- É preciso um documento/texto explicando algum tipo de escopo/ideia/projeto.
- É preciso identificar a qual repositório remoto (github) as tarefas serão linkadas caso queria a sincronizaçãoa, alternativamente, serão criados todos localmente, em markdown.
- Ainda sobre sincronização: garanta que seu GitHub CLI esteja logado corretamente! A sincronização ocorre por meio do mesmo.

Comando para adicionar todas as skills deste repositório:

```bash
npx skills add UFMGInformaticaJr/scrum-master --skill '*'
```
## Soluções Digitais
### [`UFMGInformaticaJr/scopium`](https://github.com/UFMGInformaticaJr/scopium)
#### `using-scopium`
Skill mãe do fluxo. Esta skill orquestra as demais subskills com confirmações rápidas entre etapas, garantindo um fluxo saudável e uma boa entrega.

Fluxo disparado:
`ranging` (até tudo estar modelado e sem desalinhamentos → `.scopium/raw/{project}-raw.md`) -> `writing-scope` (`.scopium/formatted/{project}.md`) -> `to-word` (`.scopium/word/{project}.docx`).

#### `ranging`
Skill responsável pela delimitação padronizada e segura do escopo. Conduz uma série de perguntas até que todas as informações estejam claras e modeladas sem exceção, salvando o escopo bruto em `.scopium/raw/{project}-raw.md`.

#### `writing-scope`
Skill que lê o escopo bruto gerado pelo `ranging` (`.scopium/raw/{project}-raw.md`) e o adapta aos modelos e exemplos padronizados, salvando o Markdown estruturado em `.scopium/formatted/{project}.md`.

#### `to-word`
Skill responsável por converter `.scopium/formatted/{project}.md` (ou outro Markdown compatível) em um Word formatado e padronizado em `.scopium/word/{project}.docx`. Esta skill tem pré-requisito Python 3.10 ou superior, Pandoc, PyYAML, `python-docx` e `docxtpl[subdoc]`. O agente irá solicitar a permissão antes de instalar localmente estas dependências.

---

## Instalação
Comando para adicionar todas as skills deste repositório:

```bash
npx skills add UFMGInformaticaJr/scopium --skill '*'
```