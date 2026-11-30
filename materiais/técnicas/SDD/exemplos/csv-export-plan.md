# Plan: Exportação de relatórios em CSV

> **Aviso:** Exemplo ilustrativo de *plan* derivado de [`csv-export-spec.md`](csv-export-spec.md).

## Estrutura de arquivos prevista

- `src/export/csv-serializer.ts` — função pura para serializar linhas em CSV (RFC 4180 + proteção contra *CSV injection* + BOM UTF-8).
- `src/tasks/export-tasks-service.ts` — valida permissão no projeto, aplica filtros, verifica limite de 10.000 linhas e chama o serializador.
- `src/routes/projects-export.ts` — rota `GET /projects/:id/tasks/export` com headers HTTP de download e tratamento de erros (`403`, `422`).
- `tests/export/csv-serializer.test.ts` — testes unitários de escape, fórmulas e lista vazia.
- `tests/routes/projects-export.test.ts` — testes de integração da rota (autorização, filtros, limite).

## Tarefas

### Tarefa 1: Criar serializador CSV seguro

- [ ] Escrever testes em `tests/export/csv-serializer.test.ts` cobrindo:
  - lista vazia retorna apenas cabeçalho com BOM UTF-8;
  - escape de vírgulas, aspas duplas e quebras de linha;
  - neutralização de valores iniciados por `=`, `+`, `-`, `@`.
- [ ] Rodar os testes e confirmar falha inicial.
- [ ] Implementar `serializeTasksToCsv(rows: ExportTaskRow[]): string` em `src/export/csv-serializer.ts`.
- [ ] Rodar os testes e confirmar aprovação.

### Tarefa 2: Implementar serviço de exportação com filtros e limite

- [ ] Escrever testes unitários/integrados para autorização, aplicação de `status`/`assigneeId`/`from`/`to` e erro de limite acima de 10.000 linhas.
- [ ] Implementar `exportProjectTasks({ projectId, userId, filters })` em `src/tasks/export-tasks-service.ts` consultando `count` antes de carregar os registros completos.
- [ ] Rodar os testes e confirmar aprovação.

### Tarefa 3: Expor endpoint HTTP

- [ ] Criar handler em `src/routes/projects-export.ts` definindo `Content-Type: text/csv; charset=utf-8` e `Content-Disposition: attachment; filename="tasks-export.csv"`.
- [ ] Escrever testes de rota em `tests/routes/projects-export.test.ts` para `200`, `403` e `422`.
- [ ] Rodar a suíte completa de testes e typecheck para validar a entrega.
