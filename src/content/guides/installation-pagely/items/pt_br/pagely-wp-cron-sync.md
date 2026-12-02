O plugin copia novos comentários, edições e exclusões do FastComments para o banco de dados do WordPress por meio de um evento WP-Cron, `fastcomments_cron_hook`. O intervalo é definido com `Sync Interval` em `Advanced Settings` na página do plugin FastComments: a cada 24 horas (o padrão), a cada hora, a cada 15 minutos ou a cada 5 minutos. Uma grande importação inicial de comentários também continua em segundo plano por meio de eventos WP-Cron únicos.

#### Como o Pagely Executa o WP-Cron

No Pagely, o WP-Cron não é executado em carregamentos de página. Um cron no nível do servidor executa as tarefas agendadas do WordPress a cada três minutos por padrão em planos VPS, e o intervalo pode ser ajustado ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). A sincronização do FastComments é executada conforme o agendamento, independentemente de as páginas serem servidas do cache, até cerca de três minutos após o horário previsto. Nenhuma alteração de configuração é necessária.

O painel do WordPress pode exibir um aviso de que `DISABLE_WP_CRON` está definido como true e que as tarefas agendadas não estão em execução. O Pagely documenta esse aviso como comportamento esperado: as tarefas agendadas são executadas pelo cron do servidor ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Verificando o Evento de Sincronização

Via SSH, liste o evento de sincronização e sua próxima execução com o WP-CLI, ou execute-o imediatamente:

[inline-code-attrs-start title = 'Verificar o Evento de Sincronização do FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Uma sincronização também pode ser iniciada na página do plugin FastComments com `Manually Sync`.