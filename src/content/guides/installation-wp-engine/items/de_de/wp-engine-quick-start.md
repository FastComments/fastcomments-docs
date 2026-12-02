1. Gehen Sie im WordPress-Admin der WP Engine-Umgebung zu `Plugins > Add Plugin`, suchen Sie nach `FastComments` und installieren und aktivieren Sie dann das Plugin.
2. Klicken Sie im Admin-Menü auf `FastComments` und schließen Sie die Einrichtung ab.
3. Fügen Sie die Domain der Website sowie die Domain `environmentname.wpenginepowered.com` jeder Umgebung, auf der Sie testen, auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) hinzu.
4. Leeren Sie den Seiten-Cache über `WP Engine > Caching > Clear All Caches` im WordPress-Admin, damit zwischengespeicherte Seiten das Widget laden.
5. Aktivieren Sie im WP Engine User Portal `Alternate cron` auf der `Utilities`-Seite der Umgebung, damit die Kommentar-Synchronisierung planmäßig ausgeführt wird.