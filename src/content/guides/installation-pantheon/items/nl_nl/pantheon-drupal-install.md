Het FastComments-module is gepubliceerd op [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Het ondersteunt Drupal 10 en 11 en vereist PHP 8.1 of nieuwer. Het Composer-pakket is `drupal/fcom` en de machine naam van de module is `fastcomments`. Het is alleen afhankelijk van de core-modules `user` en `field`.

#### Voeg de module toe met Integrated Composer

Drupal-sites op Pantheon's `drupal-composer-managed` upstream gebruiken Integrated Composer. Pantheon voert `composer install` uit wanneer code wordt gepusht, met behulp van de vastgelegde `composer.lock`, dus alleen `composer.json` en `composer.lock` worden vastgelegd. Het installeren van modules via de Drupal-beheerinterface werkt `composer.json` niet bij, en op die manier toegevoegde modules worden verwijderd door de volgende build.

1. Open in het Pantheon Site Dashboard het tabblad `Dev`, selecteer `Code` en stel de verbindingsmodus in op `Git`.
2. Klik op `Clone with Git` en voer het clone-commando uit in een terminal.
3. Voeg in de kloon de module toe en push de wijziging:

[inline-code-attrs-start title = 'Voeg de FastComments-module toe'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

De Dev-omgeving volgt de `master`-branch. Pantheon voert Composer uit en implementeert de wijziging in Dev.

#### Activeer en configureer op Dev

Activeer de module met Terminus, of via `Extend` (`/admin/modules`) op de Dev-site:

[inline-code-attrs-start title = 'Activeer de module op Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configureer de Tenant ID, API Secret en SSO-modus op `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), en voeg het veld `FastComments` toe aan de content types. Deze stappen, en de opties voor het opslaan van de API Secret buiten de database, worden beschreven in de [Drupal-gids](/guide-installation-drupal.html).

#### Implementeer naar Test en Live

1. Open het tabblad `Test`, selecteer `Deploys` en klik op `Deploy Code from Development to Test Environment`.
2. Open het tabblad `Live`, selecteer `Deploys` en klik op `Deploy Code from Test to Live Environment`.

Een implementatie verplaatst alleen code. De modulestatus en moduleconfiguratie worden opgeslagen in de database van elke omgeving. Activeer en configureer de module op Test en Live, of implementeer de configuratie met je configuratiebeheerworkflow:

[inline-code-attrs-start title = 'Activeer de module op Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

De module gebruikt geen Drupal cron, dus de uurlijkse cron van Pantheon heeft er geen invloed op. De widget laadt reacties vanuit FastComments in de browser wanneer een pagina wordt bekeken.

#### Webhook URL

De instellingenpagina van de module toont een webhook URL (`/fastcomments/webhook`) die moet worden geconfigureerd op de [FastComments webhooks-pagina](https://fastcomments.com/auth/my-account/manage-data/webhooks) voor e-mailnotificaties van reacties. De URL wordt opgebouwd vanuit het domein van de omgeving waarop de instellingenpagina wordt geopend. Open de instellingenpagina op Live met het aangepaste domein van de site, zodat de webhook naar Live verwijst en niet naar een `pantheonsite.io`-domein.