# Spec: Exportação de relatórios em CSV

> **Aviso:** Exemplo ilustrativo para demonstrar o formato de uma *spec* no fluxo de Spec-Driven Development.

## Contexto e objetivo

Gestores precisam analisar as tarefas concluídas de um projeto em planilhas externas. Hoje só é possível visualizar esses dados na tela. Queremos permitir a exportação filtrada em formato CSV (*Comma-Separated Values*).

## Requisitos funcionais

1. O endpoint `GET /projects/:id/tasks/export` deve retornar um arquivo CSV com codificação UTF-8 (com BOM para compatibilidade com Excel) e cabeçalho `Content-Disposition: attachment`.
2. Deve aceitar os filtros opcionais de query string: `status`, `assigneeId`, `from` e `to` (intervalo de data de criação).
3. Apenas usuários autenticados com papel de leitura no projeto (`member` ou `admin`) podem exportar.
4. As colunas do CSV devem ser, nesta ordem: `id`, `title`, `status`, `assignee_email`, `due_at`, `created_at`.
5. Campos de texto com vírgulas, aspas ou quebras de linha devem ser escapados conforme a RFC 4180 (aspas duplas ao redor do campo e aspas internas duplicadas).

## Casos de borda

- **Nenhum resultado encontrado:** retornar CSV válido contendo apenas a linha de cabeçalho (status HTTP `200`).
- **Caracteres especiais de planilha (*CSV injection*):** valores iniciados por `=`, `+`, `-` ou `@` devem ser prefixados com aspa simples (`'`) para evitar execução de fórmulas ao abrir em planilhas.
- **Volume grande:** limitar a exportação síncrona a 10.000 linhas; se ultrapassar, retornar `422` orientando o uso de filtros de data.

## Fora de escopo

- Exportação em XLSX ou PDF.
- Geração assíncrona em segundo plano com envio por e-mail.
- Seleção personalizada de colunas pelo usuário.

## Critérios de aceite

- [ ] Usuário sem acesso ao projeto recebe `403`.
- [ ] Filtros `status`, `from` e `to` restringem corretamente as linhas exportadas.
- [ ] Títulos com vírgulas, aspas ou prefixo `=1+1` são escapados e neutralizados com segurança.
- [ ] Consulta vazia retorna status `200` com cabeçalho CSV intacto.
- [ ] Consultas acima de 10.000 registros retornam `422` com mensagem clara.
