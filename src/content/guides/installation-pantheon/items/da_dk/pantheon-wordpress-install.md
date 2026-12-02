På Pantheon kan kode kun tilføjes eller ændres i Dev-miljøet (og Multidev-miljøer). Test og Live modtager kode gennem deploys, og deres kode er skrivebeskyttet. Installation af et plugin fra WordPress-dashboardet fungerer kun på Dev i SFTP-forbindelsestilstand. Hvis WordPress beder om FTP-oplysninger, er miljøet eller forbindelsestilstanden forkert.

#### Installer på Dev

1. I Pantheon Site Dashboard skal du åbne fanen `Dev`, vælge `Code` og indstille forbindelsestilstanden til `SFTP`.
2. Klik på `Site Admin` for at åbne WordPress-dashboardet for Dev.
3. Gå til `Plugins > Add New`, søg efter `FastComments`, og klik på `Install Now`.
4. Vend tilbage til Site Dashboard, gennemgå de afventende ændringer, indtast en commit-besked, og klik på `Commit`.

Pluginet er også tilgængeligt fra [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Baseret på Pantheons `wordpress-composer-managed` upstream tilføjes plugins med Composer i stedet, fra WordPress.org-spejlingen, der er konfigureret i sitens `composer.json` (WPackagist eller WP Packages).

#### Deploy til Test og Live

1. Åbn fanen `Test`, vælg `Deploys`, og klik på `Deploy Code from Development to Test Environment`.
2. Åbn fanen `Live`, vælg `Deploys`, og klik på `Deploy Code from Test to Live Environment`.

Pluginaktivering gemmes i databasen, og hvert miljø har sin egen database. Aktivér pluginet i hvert miljø, hvor du ønsker FastComments, fra `Plugins` i det pågældende miljøs WordPress-dashboard.

De samme trin med Terminus:

[inline-code-attrs-start title = 'Installer og deploy med Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Kør opsætningen på Live

Klik på `FastComments` i WordPress' venstre navigation på Live-siden, og følg opsætningstrinene. Live-databasen indeholder sitens nuværende kommentarer, så kør opsætningen der for at uploade dem til FastComments. Opsætningen er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

#### Netværkskrav

Alle anmodinger fra pluginet er udgående HTTPS-anmodninger fra Pantheon til `fastcomments.com`, eller til `eu.fastcomments.com` for EU-konti. Pluginets REST-ruter under `/wp-json/fastcomments/v1/api/` bruges af pluginets admin-sider og kræver en administrator.