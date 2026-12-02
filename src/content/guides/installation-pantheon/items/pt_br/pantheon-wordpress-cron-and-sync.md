O plugin copia os comentários do FastComments de volta para o banco de dados do WordPress com um evento WP-Cron, `fastcomments_cron_hook`. A cópia é mantida para backups e para plugins que leem os comentários do WordPress. Os comentários são exibidos aos visitantes a partir do FastComments, portanto o cronograma de sincronização não afeta o que os visitantes veem.

#### Intervalo de Sincronização

Escolha com que frequência a sincronização é executada com a configuração `Sync Interval` na página `Advanced Settings` do plugin:

- A cada 24 horas (padrão)
- A cada hora
- A cada 15 minutos
- A cada 5 minutos

#### Como o Pantheon Executa o WP-Cron

O upstream do WordPress do Pantheon desativa o WP-Cron nas requisições de página. Em vez disso, o Pantheon Cron executa `wp cron event run --due-now` uma vez por hora em cada ambiente. Ele não é executado em ambientes ociosos que foram desligados (spun down), e uma execução do cron pode levar no máximo 180 segundos ([Documentação do Pantheon: Cron para WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Os intervalos `Every 24 hours` e `Every hour` são executados conforme o cronograma com o Pantheon Cron. Os intervalos `Every 15 minutes` e `Every 5 minutes` são executados no máximo uma vez por hora, a menos que um serviço externo chame o cron do site. Para executar o cron com mais frequência, a documentação do Pantheon descreve como desativar o WP-Cron no `wp-config.php` acima do `require_once` para `wp-config-pantheon.php`, e chamar `https://example.com/wp-cron.php?doing_wp_cron` a partir de um serviço de cron externo, por exemplo a cada 15 minutos.

No WordPress Multisite, o Pantheon Cron é desativado por padrão e o WP-Cron padrão é executado nas requisições de página.

#### Upload Inicial de Comentários

Durante a configuração, o plugin envia os comentários existentes do WordPress para o FastComments enquanto a página de configuração está aberta. Se a página de configuração for fechada antes do upload terminar, o upload continua por meio de eventos WP-Cron únicos, que no Pantheon são executados com o Pantheon Cron uma vez por hora. Mantenha a página de configuração aberta até que o upload seja concluído.

#### Executando a Sincronização Manualmente

A sincronização pode ser iniciada a qualquer momento no painel do plugin com `Manually Sync`, conforme descrito no [guia do WordPress](/guide-installation-wordpress.html). Com o Terminus, execute os eventos WP-Cron pendentes de um ambiente:

[inline-code-attrs-start title = 'Executar Eventos Cron Pendentes com Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]