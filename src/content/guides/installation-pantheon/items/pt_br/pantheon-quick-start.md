O código é adicionado no ambiente Dev e implantado em Test e Live. Cada ambiente tem seu próprio banco de dados, então o plugin ou módulo é ativado e configurado em cada ambiente.

#### WordPress

1. Defina o ambiente Dev para o modo de conexão SFTP, instale o plugin FastComments em `Plugins > Add New` no painel do WordPress do site Dev, e faça commit da alteração no Pantheon Site Dashboard.
2. Implante o código em Test e Live, e ative o plugin no Live.
3. Execute a configuração do FastComments no Live.
4. Opcionalmente, escolha `Every hour` como o `Sync Interval` nas `Advanced Settings` do plugin. O Pantheon Cron executa o WP-Cron uma vez por hora.

#### Drupal

1. Em um clone local do repositório do site, execute `composer require drupal/fcom`, faça commit de `composer.json` e `composer.lock`, e envie para o Dev.
2. Habilite o módulo com `terminus drush <site>.dev -- en fastcomments -y`, e configure-o em `/admin/config/content/fastcomments`.
3. Implante o código em Test e Live, depois habilite e configure o módulo em cada ambiente.

#### Ambos

Adicione o domínio personalizado do site e os domínios `pantheonsite.io` que você usa na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains). Nenhuma configuração do Global CDN precisa ser alterada.