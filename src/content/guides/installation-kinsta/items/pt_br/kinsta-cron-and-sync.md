O plugin copia os comentários do FastComments de volta para o banco de dados do WordPress com um evento WP-Cron, `fastcomments_cron_hook`. A cópia é mantida para backups e para plugins que leem os comentários do WordPress. Os comentários são exibidos aos visitantes a partir do FastComments, então o cronograma de sincronização não afeta o que os visitantes veem.

#### Intervalo de Sincronização

Escolha com que frequência a sincronização é executada com a configuração `Sync Interval` na página `Advanced Settings` do plugin:

- A cada 24 horas (padrão)
- A cada hora
- A cada 15 minutos
- A cada 5 minutos

#### Como o Kinsta Executa o WP-Cron

O Kinsta executa um cron job no servidor em todos os sites que executam o WP-Cron a cada 15 minutos ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). O WordPress também executa o WP-Cron durante requisições de página que chegam ao WordPress, a menos que `DISABLE_WP_CRON` esteja definido como `true` em `wp-config.php`. Páginas servidas pelo cache de páginas do Kinsta não chegam ao WordPress.

Com o cron do servidor, os intervalos diário, horário e de 15 minutos são executados conforme o cronograma sem configuração adicional. O intervalo de 5 minutos é executado apenas com a frequência do WP-Cron. O suporte do Kinsta pode reduzir o intervalo do cron do servidor para um site, e o intervalo mínimo que o Kinsta permite para cron jobs no servidor é de 5 minutos ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Upload Inicial de Comentários

Durante a configuração, o plugin faz o upload dos comentários existentes do WordPress para o FastComments enquanto a página de configuração está aberta. Se a página de configuração for fechada antes do upload terminar, o upload continua por meio de eventos WP-Cron únicos, avançando a cada execução do WP-Cron: a cada 15 minutos pelo cron do servidor do Kinsta, ou antes em requisições que chegam ao WordPress. Mantenha a página de configuração aberta até que o upload seja concluído.

#### Executando a Sincronização Manualmente

A sincronização pode ser iniciada a qualquer momento no painel do plugin com `Manually Sync`, conforme descrito no [guia do WordPress](/guide-installation-wordpress.html). Via SSH, o WP-CLI pode executar o evento diretamente:

[inline-code-attrs-start title = 'Executar a sincronização do FastComments com WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]