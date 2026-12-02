FastComments-modulet er udgivet på [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Det understøtter Drupal 10 og 11 og kræver PHP 8.1 eller nyere. Composer-pakken er `drupal/fcom` og modulets maskinnavn er `fastcomments`. Det afhænger kun af core-modulerne `user` og `field`.

#### Tilføj modulet med Integrated Composer

Drupal-sider på Pantheons `drupal-composer-managed` upstream bruger Integrated Composer. Pantheon kører `composer install`, når kode pushes, med brug af den committet `composer.lock`, så kun `composer.json` og `composer.lock` committes. Installation af moduler fra Drupal-administrationsgrænsefladen opdaterer ikke `composer.json`, og moduler tilføjet på den måde fjernes ved næste build.

1. I Pantheon Site Dashboard skal du åbne fanen `Dev`, vælge `Code` og sætte forbindelsestilstanden til `Git`.
2. Klik på `Clone with Git` og kør clone-kommandoen i en terminal.
3. I klonen skal du tilføje modulet og pushe ændringen:

[inline-code-attrs-start title = 'Tilføj FastComments-modulet'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev-miljøet følger `master`-branchen. Pantheon kører Composer og udruller ændringen til Dev.

#### Aktivér og konfigurer på Dev

Aktivér modulet med Terminus, eller fra `Extend` (`/admin/modules`) på Dev-siden:

[inline-code-attrs-start title = 'Aktivér modulet på Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Konfigurer Tenant ID, API Secret og SSO-tilstand under `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), og tilføj `FastComments`-feltet til indholdstyper. Disse trin, samt mulighederne for at gemme API Secret uden for databasen, er beskrevet i [Drupal-guiden](/guide-installation-drupal.html).

#### Udrul til Test og Live

1. Åbn fanen `Test`, vælg `Deploys` og klik på `Deploy Code from Development to Test Environment`.
2. Åbn fanen `Live`, vælg `Deploys` og klik på `Deploy Code from Test to Live Environment`.

En deploy flytter kun kode. Modulstatus og modulkonfiguration gemmes i hvert miljøs database. Aktivér og konfigurer modulet på Test og Live, eller udrul konfigurationen med din workflow til konfigurationsstyring:

[inline-code-attrs-start title = 'Aktivér modulet på Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Modulet bruger ikke Drupal cron, så Pantheons timelige cron påvirker det ikke. Widgetten indlæser kommentarer fra FastComments i browseren, når en side vises.

#### Webhook-URL

Modulets indstillingsside viser en webhook-URL (`/fastcomments/webhook`), som skal konfigureres på [FastComments webhooks-siden](https://fastcomments.com/auth/my-account/manage-data/webhooks) til notifikations-e-mails om kommentarer. URL'en bygges ud fra domænet for det miljø, hvor indstillingssiden åbnes. Åbn indstillingssiden på Live med sitets brugerdefinerede domæne, så webhook'en peger på Live og ikke på et `pantheonsite.io`-domæne.