Auf Pantheon kann Code nur in der Dev-Umgebung (und in Multidev-Umgebungen) hinzugefügt oder geändert werden. Test und Live erhalten Code über Deployments, und ihr Code ist schreibgeschützt. Die Installation eines Plugins über das WordPress-Dashboard funktioniert nur auf Dev im SFTP-Verbindungsmodus. Wenn WordPress nach FTP-Zugangsdaten fragt, ist die Umgebung oder der Verbindungsmodus falsch.

#### Installation auf Dev

1. Öffnen Sie im Pantheon Site Dashboard den Tab `Dev`, wählen Sie `Code` und stellen Sie den Verbindungsmodus auf `SFTP` ein.
2. Klicken Sie auf `Site Admin`, um das WordPress-Dashboard von Dev zu öffnen.
3. Gehen Sie zu `Plugins > Add New`, suchen Sie nach `FastComments` und klicken Sie auf `Install Now`.
4. Kehren Sie zum Site Dashboard zurück, prüfen Sie die ausstehenden Änderungen, geben Sie eine Commit-Nachricht ein und klicken Sie auf `Commit`.

Das Plugin ist auch über [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) verfügbar. Websites, die auf Pantheons `wordpress-composer-managed` Upstream basieren, fügen Plugins stattdessen mit Composer hinzu – über den in der `composer.json` der Website konfigurierten WordPress.org-Spiegel (WPackagist oder WP Packages).

#### Deployment auf Test und Live

1. Öffnen Sie den Tab `Test`, wählen Sie `Deploys` und klicken Sie auf `Deploy Code from Development to Test Environment`.
2. Öffnen Sie den Tab `Live`, wählen Sie `Deploys` und klicken Sie auf `Deploy Code from Test to Live Environment`.

Die Plugin-Aktivierung wird in der Datenbank gespeichert, und jede Umgebung hat ihre eigene Datenbank. Aktivieren Sie das Plugin in jeder Umgebung, in der Sie FastComments verwenden möchten, über `Plugins` im WordPress-Dashboard der jeweiligen Umgebung.

Dieselben Schritte mit Terminus:

[inline-code-attrs-start title = 'Installation und Deployment mit Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Einrichtung auf Live durchführen

Klicken Sie in der linken WordPress-Navigation der Live-Website auf `FastComments` und folgen Sie den Einrichtungsschritten. Die Live-Datenbank enthält die aktuellen Kommentare der Website, führen Sie die Einrichtung daher dort durch, um sie zu FastComments hochzuladen. Die Einrichtung ist im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben.

#### Netzwerkanforderungen

Alle vom Plugin ausgeführten Anfragen sind ausgehende HTTPS-Anfragen von Pantheon an `fastcomments.com` bzw. an `eu.fastcomments.com` für EU-Konten. Die REST-Routen des Plugins unter `/wp-json/fastcomments/v1/api/` werden von den Admin-Seiten des Plugins verwendet und erfordern einen Administrator.