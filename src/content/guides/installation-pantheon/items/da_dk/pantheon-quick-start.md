Kode tilføjes på Dev-miljøet og deployes til Test og Live. Hvert miljø har sin egen database, så pluginnet eller modulet aktiveres og konfigureres på hvert miljø.

#### WordPress

1. Sæt Dev-miljøet til SFTP-forbindelsestilstand, installér FastComments-pluginnet fra `Plugins > Add New` i Dev-sidens WordPress-dashboard, og commit ændringen i Pantheon Site Dashboard.
2. Deploy koden til Test og Live, og aktivér pluginnet på Live.
3. Kør FastComments-opsætningen på Live.
4. Vælg eventuelt `Every hour` som `Sync Interval` i pluginnets `Advanced Settings`. Pantheon Cron kører WP-Cron én gang i timen.

#### Drupal

1. I en lokal klon af sidens repository, kør `composer require drupal/fcom`, commit `composer.json` og `composer.lock`, og push til Dev.
2. Aktivér modulet med `terminus drush <site>.dev -- en fastcomments -y`, og konfigurér det på `/admin/config/content/fastcomments`.
3. Deploy koden til Test og Live, og aktivér og konfigurér derefter modulet på hvert miljø.

#### Begge

Tilføj sidens brugerdefinerede domæne og de `pantheonsite.io`-domæner, du bruger, på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains). Der skal ikke ændres nogen Global CDN-indstillinger.