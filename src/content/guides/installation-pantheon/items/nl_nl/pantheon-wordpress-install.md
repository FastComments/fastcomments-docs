Op Pantheon kan code alleen worden toegevoegd of gewijzigd in de Dev-omgeving (en Multidev-omgevingen). Test en Live ontvangen code via deploys, en hun code is read-only. Het installeren van een plugin vanuit het WordPress-dashboard werkt alleen op Dev in SFTP-verbindingsmodus. Als WordPress om FTP-credentials vraagt, is de omgeving of de verbindingsmodus verkeerd.

#### Installeren op Dev

1. Open in het Pantheon Site Dashboard het tabblad `Dev`, selecteer `Code`, en zet de verbindingsmodus op `SFTP`.
2. Klik op `Site Admin` om het WordPress-dashboard van Dev te openen.
3. Ga naar `Plugins > Add New`, zoek naar `FastComments`, en klik op `Install Now`.
4. Ga terug naar het Site Dashboard, bekijk de wachtende wijzigingen, voer een commit message in, en klik op `Commit`.

De plugin is ook beschikbaar via [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Sites gebaseerd op Pantheon's `wordpress-composer-managed` upstream voegen plugins toe met Composer, vanuit de WordPress.org-mirror die is geconfigureerd in de `composer.json` van de site (WPackagist of WP Packages).

#### Deployen naar Test en Live

1. Open het tabblad `Test`, selecteer `Deploys`, en klik op `Deploy Code from Development to Test Environment`.
2. Open het tabblad `Live`, selecteer `Deploys`, en klik op `Deploy Code from Test to Live Environment`.

Plugin-activatie wordt opgeslagen in de database, en elke omgeving heeft zijn eigen database. Activeer de plugin in elke omgeving waar je FastComments wilt, via `Plugins` in het WordPress-dashboard van die omgeving.

Dezelfde stappen met Terminus:

[inline-code-attrs-start title = 'Installeren en deployen met Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### De setup uitvoeren op Live

Klik op `FastComments` in de WordPress-linkernavigatie van de Live site en volg de setup-stappen. De Live-database bevat de huidige reacties van de site, dus voer de setup daar uit om deze naar FastComments te uploaden. De setup wordt beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

#### Netwerkvereisten

Alle verzoeken die de plugin doet zijn uitgaande HTTPS-verzoeken van Pantheon naar `fastcomments.com`, of naar `eu.fastcomments.com` voor EU-accounts. De REST-routes van de plugin onder `/wp-json/fastcomments/v1/api/` worden gebruikt door de beheerpagina's van de plugin en vereisen een administrator.