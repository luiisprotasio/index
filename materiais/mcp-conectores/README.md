# MCP e Conectores: ligando seu agente ao mundo externo

Agentes de IA trabalham melhor quando consultam seus sistemas reais em vez de depender apenas do que você cola no chat. MCP e conectores fazem essa ponte entre a ferramenta de IA e os serviços que você já usa.

## MCP: Model Context Protocol

**MCP** (*Model Context Protocol*) é um protocolo aberto que padroniza como aplicações de IA conversam com fontes de dados e serviços externos.

O protocolo funciona em duas pontas:

- **Cliente MCP:** a ferramenta onde você conversa com o agente (como Antigravity, Claude Code ou Codex).
- **Servidor MCP:** o programa ou serviço que expõe **ferramentas** (*tools*, ações que o agente executa) e **recursos** (*resources*, dados que o agente lê).

Sem um padrão comum, cada ferramenta de IA precisa de código próprio para falar com Notion, GitHub ou um banco de dados. Com MCP, você configura um servidor uma vez e qualquer cliente compatível passa a enxergar aquelas capacidades.

Para detalhes técnicos e especificações do protocolo, consulte a [documentação oficial do Model Context Protocol](https://modelcontextprotocol.io/introduction).

## Conectores

Um **conector** (*connector*) é a integração pronta que você ativa na sua ferramenta de IA para acessar um serviço específico, já com autenticação e controle de permissões. Muitos conectores usam MCP por baixo dos panos; outros funcionam como integrações nativas da própria plataforma.

Quando você precisa conectar algo que não vem pronto na interface da ferramenta, você instala um **servidor MCP** ou **plugin** na sua máquina (ou aponta para um servidor remoto).

Antes de ativar qualquer conector, confira quais permissões ele pede (somente leitura ou escrita e exclusão). O agente executa ações usando as suas credenciais.

### Conectores usuais

- **Figma:** lê telas, componentes, estilos e comentários de arquivos de design para o agente implementar interfaces fiéis ao protótipo.
- **GitHub:** consulta repositórios, *issues*, *pull requests*  e comentários de revisão, além de abrir PRs e ler histórico de commits.
- **Google Drive:** busca, lê e exporta documentos, planilhas e apresentações, além de criar ou organizar arquivos em pastas compartilhadas.
- **Notion:** lê e atualiza páginas, wikis e bases de dados do time, útil para consultar especificações ou registrar decisões técnicas.
- **Nibo:** acessa dados financeiros e contábeis (como lançamentos, contas e documentos fiscais) para automatizar consultas e conferências em rotinas administrativas.

### Outros conectores e plugins essenciais

Além dos conectores de escritório e design, alguns servidores MCP e plugins fazem diferença direta no desenvolvimento:

- **Context7 ([`upstash/context7`](https://github.com/upstash/context7)):** puxa documentação atualizada e exemplos da versão exata da biblioteca que você está usando, evitando que o agente gere código com APIs antigas.
- **Playwright ([`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp)):** controla um navegador real para o agente testar fluxos da aplicação, inspecionar a página e capturar erros de console.
- **Banco de dados (PostgreSQL / Supabase):** lê o esquema das tabelas e executa consultas de leitura para o agente entender os dados reais antes de escrever migrações ou queries.
