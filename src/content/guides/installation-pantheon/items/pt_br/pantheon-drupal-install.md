O módulo FastComments é publicado em [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Ele suporta Drupal 10 e 11 e requer PHP 8.1 ou mais recente. O pacote Composer é `drupal/fcom` e o nome de máquina do módulo é `fastcomments`. Ele depende apenas dos módulos core `user` e `field`.

#### Adicionar o Módulo com Integrated Composer

Sites Drupal no upstream `drupal-composer-managed` da Pantheon usam o Integrated Composer. A Pantheon executa `composer install` quando o código é enviado, usando o `composer.lock` commitado, de modo que apenas `composer.json` e `composer.lock` são commitados. Instalar módulos pela interface administrativa do Drupal não atualiza o `composer.json`, e módulos adicionados dessa forma são removidos pelo próximo build.

1. No Painel do Site da Pantheon, abra a aba `Dev`, selecione `Code` e defina o modo de conexão como `Git`.
2. Clique em `Clone with Git` e execute o comando de clone em um terminal.
3. No clone, adicione o módulo e envie a alteração:

[inline-code-attrs-start title = 'Adicionar o Módulo FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

O ambiente Dev acompanha o branch `master`. A Pantheon executa o Composer e implanta a alteração no Dev.

#### Habilitar e Configurar no Dev

Habilite o módulo com o Terminus, ou em `Extend` (`/admin/modules`) no site Dev:

[inline-code-attrs-start title = 'Habilitar o Módulo no Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configure o Tenant ID, o API Secret e o modo SSO em `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), e adicione o campo `FastComments` aos tipos de conteúdo. Esses passos, e as opções para armazenar o API Secret fora do banco de dados, estão descritos no [guia do Drupal](/guide-installation-drupal.html).

#### Implantar em Test e Live

1. Abra a aba `Test`, selecione `Deploys` e clique em `Deploy Code from Development to Test Environment`.
2. Abra a aba `Live`, selecione `Deploys` e clique em `Deploy Code from Test to Live Environment`.

Uma implantação move apenas o código. O status do módulo e a configuração do módulo são armazenados no banco de dados de cada ambiente. Habilite e configure o módulo em Test e Live, ou implante a configuração com seu fluxo de trabalho de gerenciamento de configuração:

[inline-code-attrs-start title = 'Habilitar o Módulo no Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

O módulo não usa o cron do Drupal, portanto o cron por hora da Pantheon não o afeta. O widget carrega os comentários do FastComments no navegador quando uma página é visualizada.

#### URL do Webhook

A página de configurações do módulo mostra uma URL de webhook (`/fastcomments/webhook`) para configurar na [página de webhooks do FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) para os e-mails de notificação de comentários. A URL é construída a partir do domínio do ambiente em que a página de configurações é aberta. Abra a página de configurações no Live com o domínio personalizado do site, para que o webhook aponte para o Live e não para um domínio `pantheonsite.io`.