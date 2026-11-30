# Spec: Lembretes de tarefas por e-mail

> **Aviso:** Exemplo ilustrativo para demonstrar o formato de uma *spec* no fluxo de Spec-Driven Development.

## Contexto e objetivo

Usuários de um aplicativo de gestão de tarefas frequentemente perdem prazos porque não abrem o painel todos os dias. Queremos enviar um lembrete por e-mail 24 horas antes do vencimento de uma tarefa pendente.

## Requisitos funcionais

1. Uma rotina agendada (*job*) deve verificar periodicamente tarefas com prazo de vencimento entre 23h e 24h a partir do momento da execução.
2. Apenas tarefas com status `pending` ou `in_progress` devem gerar lembrete. Tarefas `done` ou `archived` devem ser ignoradas.
3. Cada tarefa pode receber no máximo **um** lembrete automático de "24h antes", mesmo que a rotina rode mais de uma vez nessa janela (idempotência).
4. O e-mail deve conter: título da tarefa, nome do projeto, data/hora de vencimento no fuso horário configurado pelo usuário e link direto para a tarefa.
5. Usuários que desativaram notificações por e-mail nas preferências da conta não devem receber o lembrete.

## Casos de borda

- **Tarefa sem responsável:** não enviar e-mail; registrar aviso em log para diagnóstico.
- **Prazo alterado após envio:** se o usuário adiar o prazo em mais de 24h, o controle de envio daquele lembrete pode ser reiniciado (opcional para uma fase futura; nesta versão, mantém-se o registro simples de envio único).
- **Falha no provedor de e-mail:** registrar o erro sem marcar o lembrete como enviado, permitindo nova tentativa na próxima execução enquanto ainda estiver na janela.

## Fora de escopo

- Lembretes por push, SMS ou Slack.
- Configuração de múltiplos horários de antecedência pelo usuário (ex.: 1h, 3 dias).
- Resumo diário consolidado (*digest*) em um único e-mail.

## Critérios de aceite

- [ ] Tarefa pendente com vencimento em 23h30 gera exatamente 1 e-mail para o responsável com notificações ativas.
- [ ] Segunda execução da rotina na mesma janela não envia e-mail duplicado para a mesma tarefa.
- [ ] Tarefa concluída (`done`) ou de usuário com notificações desativadas não gera envio.
- [ ] Falha no serviço de e-mail mantém a tarefa elegível para nova tentativa sem derrubar o processamento das demais tarefas.
