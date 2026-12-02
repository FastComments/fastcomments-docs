Code wordt toegevoegd op de Dev-omgeving en uitgerold naar Test en Live. Elke omgeving heeft zijn eigen database, dus de plugin of module wordt op elke omgeving geactiveerd en geconfigureerd.

#### WordPress

1. Zet de Dev-omgeving in de SFTP-verbindingsmodus, installeer de FastComments-plugin via `Plugins > Add New` in het WordPress-dashboard van de Dev-site en commit de wijziging in het Pantheon Site Dashboard.
2. Rol de code uit naar Test en Live en activeer de plugin op Live.
3. Voer de FastComments-setup uit op Live.
4. Kies optioneel `Every hour` als `Sync Interval` in de `Advanced Settings` van de plugin. Pantheon Cron voert WP-Cron één keer per uur uit.

#### Drupal

1. Voer in een lokale kloon van de site-repository `composer require drupal/fcom` uit, commit `composer.json` en `composer.lock` en push naar Dev.
2. Activeer de module met `terminus drush <site>.dev -- en fastcomments -y` en configureer deze op `/admin/config/content/fastcomments`.
3. Rol de code uit naar Test en Live en activeer en configureer de module vervolgens op elke omgeving.

#### Beide

Voeg het aangepaste domein van de site en de `pantheonsite.io`-domeinen die je gebruikt toe op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains). Er hoeven geen Global CDN-instellingen te worden gewijzigd.