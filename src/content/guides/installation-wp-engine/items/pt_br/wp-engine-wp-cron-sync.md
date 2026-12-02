O plugin copia novos comentários, edições e exclusões do FastComments para o banco de dados do WordPress por meio de um evento WP-Cron, `fastcomments_cron_hook`. O intervalo é definido com `Sync Interval` em `Advanced Settings` na página do plugin FastComments: a cada 24 horas (o padrão), a cada hora, a cada 15 minutos ou a cada 5 minutos. Uma grande importação inicial de comentários também continua em segundo plano por meio de eventos WP-Cron únicos.

#### Comportamento padrão do WP-Cron

Por padrão, o WP-Cron verifica eventos pendentes quando uma página é carregada, então os eventos são executados apenas quando o site recebe tráfego. A WP Engine documenta o baixo tráfego como o motivo mais comum de um evento perder seu horário agendado ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Visualizações de página servidas pelo cache de página não são processadas pelo PHP e não acionam o WP-Cron, então em um site onde a maior parte do tráfego anônimo é armazenada em cache, a sincronização do FastComments pode ser executada depois do intervalo selecionado.

#### Ativando o Alternate Cron

O Alternate Cron da WP Engine é um serviço no servidor que solicita `wp-cron.php` a cada minuto e executa os eventos pendentes. Ative-o para cada ambiente onde o plugin está ativo:

1. No WP Engine User Portal, vá para a página `Sites` e selecione o ambiente.
2. Clique em `Utilities` no menu à esquerda. Pode ser necessário expandir o menu suspenso `Advanced`.
3. Ative a opção `Alternate cron`.

O Alternate Cron define `define( 'DISABLE_WP_CRON', true );` no `wp-config.php` do ambiente. Adicionar essa linha manualmente não ativa o Alternate Cron.

O Alternate Cron funciona com a proteção por senha da WP Engine. Ele não funciona em ambientes protegidos por outros métodos, como autenticação básica, porque o `wp-cron.php` deve permanecer publicamente acessível. O WP-Cron também não funciona em sites atrás de autenticação básica.

#### Verificando o evento de sincronização

Via SSH, liste o evento de sincronização e seu próximo horário de execução com o WP-CLI, ou execute-o imediatamente:

[inline-code-attrs-start title = 'Verificar o evento de sincronização do FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Uma sincronização também pode ser iniciada na página do plugin FastComments com `Manually Sync`.