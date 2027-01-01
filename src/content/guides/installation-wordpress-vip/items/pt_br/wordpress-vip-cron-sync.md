O plugin copia novos comentários, edições e exclusões do FastComments para o banco de dados do WordPress com um evento WP-Cron, `fastcomments_cron_hook`. A cópia é mantida para backups e para plugins que leem os comentários do WordPress. Os comentários são exibidos aos visitantes a partir do FastComments, portanto o agendamento da sincronização não afeta o que os visitantes veem.

#### Como o WordPress VIP Executa o Cron

O WordPress VIP executa eventos WP-Cron com o plugin Cron Control. Um runner verifica eventos pendentes a cada 30 segundos e os executa em contêineres separados daqueles que atendem às requisições web. Visualizações de página não acionam o cron, e o `wp-cron.php` está desabilitado ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

A sincronização do FastComments usa as funções padrão do WP-Cron e não requer nenhuma configuração do Cron Control. Ela é executada conforme o agendamento, independentemente do tráfego do site ou do cache de páginas.

#### Intervalo de Sincronização

O intervalo é definido com `Sync Interval` em `Advanced Settings` na página do plugin FastComments:

- A cada 24 horas (padrão)
- A cada hora
- A cada 15 minutos
- A cada 5 minutos

A documentação do WordPress VIP afirma que eventos cron executados com frequência maior que a cada 15 minutos [podem impactar significativamente o desempenho do site](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Use um intervalo de 15 minutos ou mais.

#### Upload Inicial de Comentários

Se a página de configuração for fechada enquanto os comentários existentes estão sendo enviados, o upload continua por meio de eventos únicos no hook `fastcomments_send_comments_continue_hook`. Cada evento envia comentários por cerca de 15 segundos e agenda o próximo, até que todos os comentários sejam enviados.

#### Verificando o Evento de Sincronização

Com o VIP-CLI, liste o evento de sincronização e sua próxima execução, ou execute-o imediatamente:

[inline-code-attrs-start title = 'Verificar o Evento de Sincronização do FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Em uma rede multisite, adicione `--url=<site-url>` para selecionar o site.

Uma sincronização também pode ser iniciada na página do plugin FastComments com `Manually Sync`. O evento encerra sem sincronizar em um ambiente onde o FastComments está pausado, conforme descrito em [Environments and Data Sync](#wordpress-vip-environments).