# Plan: Lembretes de tarefas por e-mail

> **Aviso:** Exemplo ilustrativo de *plan* derivado de [`task-reminders-spec.md`](task-reminders-spec.md).

## Estrutura de arquivos prevista

- `src/db/migrations/20260401_add_reminder_sent_at.sql` — adiciona coluna `reminder_sent_at` (nullable timestamp) na tabela `tasks`.
- `src/tasks/reminder-query.ts` — consulta tarefas elegíveis (status aberto, vencimento na janela de 23h–24h, `reminder_sent_at IS NULL`, responsável com e-mail ativo).
- `src/tasks/send-task-reminders.ts` — orquestra o envio, formata a data no fuso do usuário, chama o cliente de e-mail e marca `reminder_sent_at` somente após sucesso.
- `tests/tasks/send-task-reminders.test.ts` — testes unitários e de integração cobrindo elegibilidade, idempotência e falha parcial.

## Tarefas

### Tarefa 1: Adicionar campo de controle de envio no banco

- [ ] Criar migração adicionando `reminder_sent_at TIMESTAMP NULL` em `tasks` e índice parcial para `(due_at) WHERE reminder_sent_at IS NULL`.
- [ ] Atualizar o tipo/modelo `Task` para expor `reminderSentAt: Date | null`.
- [ ] Verificar que a migração aplica e reverte sem erros em ambiente local.

### Tarefa 2: Implementar consulta de tarefas elegíveis

- [ ] Escrever teste em `tests/tasks/send-task-reminders.test.ts` garantindo que:
  - tarefas `pending`/`in_progress` entre `now + 23h` e `now + 24h` são retornadas;
  - tarefas `done`, `archived`, sem responsável, com `reminder_sent_at` preenchido ou usuário com `email_notifications = false` ficam fora.
- [ ] Rodar o teste e confirmar que falha antes da implementação.
- [ ] Implementar `findTasksDueForReminder(now: Date)` em `src/tasks/reminder-query.ts`.
- [ ] Rodar os testes e confirmar aprovação.

### Tarefa 3: Implementar envio idempotente e tratamento de falhas

- [ ] Escrever testes para:
  - envio bem-sucedido preenche `reminder_sent_at` e formata o horário no fuso do usuário;
  - falha no cliente de e-mail em uma tarefa registra erro, não preenche `reminder_sent_at` e continua processando as demais tarefas.
- [ ] Rodar os testes e confirmar falha inicial.
- [ ] Implementar `sendTaskReminders({ now, mailer, logger })` em `src/tasks/send-task-reminders.ts`.
- [ ] Rodar toda a suíte de `tests/tasks/send-task-reminders.test.ts` e verificar que passa.

### Tarefa 4: Registrar rotina no agendador

- [ ] Conectar `sendTaskReminders` ao agendador existente para rodar a cada 30 minutos.
- [ ] Executar verificação final (lint, typecheck e testes) antes de concluir.
