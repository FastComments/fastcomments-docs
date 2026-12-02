Code wird in der Dev-Umgebung hinzugefügt und nach Test und Live deployt. Jede Umgebung hat ihre eigene Datenbank, daher muss das Plugin oder Modul in jeder Umgebung aktiviert und konfiguriert werden.

#### WordPress

1. Stellen Sie die Dev-Umgebung auf den SFTP-Verbindungsmodus ein, installieren Sie das FastComments-Plugin über `Plugins > Add New` im WordPress-Dashboard der Dev-Site und committen Sie die Änderung im Pantheon Site Dashboard.
2. Deployen Sie den Code nach Test und Live und aktivieren Sie das Plugin auf Live.
3. Führen Sie das FastComments-Setup auf Live aus.
4. Wählen Sie optional `Every hour` als `Sync Interval` in den `Advanced Settings` des Plugins. Pantheon Cron führt WP-Cron einmal pro Stunde aus.

#### Drupal

1. Führen Sie in einem lokalen Klon des Site-Repositorys `composer require drupal/fcom` aus, committen Sie `composer.json` und `composer.lock` und pushen Sie nach Dev.
2. Aktivieren Sie das Modul mit `terminus drush <site>.dev -- en fastcomments -y` und konfigurieren Sie es unter `/admin/config/content/fastcomments`.
3. Deployen Sie den Code nach Test und Live und aktivieren und konfigurieren Sie dann das Modul in jeder Umgebung.

#### Beide

Fügen Sie die benutzerdefinierte Domain der Website und die von Ihnen verwendeten `pantheonsite.io`-Domains auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) hinzu. Es müssen keine Global CDN-Einstellungen geändert werden.