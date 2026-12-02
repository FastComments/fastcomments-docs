Kinsta-Seiten verwenden den standardmäßigen WordPress-Plugin-Installer. MyKinsta kann bereits installierte Plugins aktualisieren, aktivieren und deaktivieren, aber neue Plugins werden über WordPress installiert.

#### Installation über WordPress

1. Melden Sie sich im WordPress-Dashboard der Seite an.
2. Gehen Sie zu `Plugins > Add New` und suchen Sie nach `FastComments`.
3. Klicken Sie auf `Install Now` und dann auf `Activate`.

Das Plugin kann auch von [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) heruntergeladen und über `Plugins > Add New > Upload Plugin` hochgeladen werden.

FastComments ist nicht auf Kinstas [Liste gesperrter und inkompatibler Plugins](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) enthalten, daher blockiert Kinsta die Installation nicht.

#### Einrichtung durchführen

Klicken Sie in der linken WordPress-Navigation auf `FastComments` und folgen Sie den Schritten zur Einrichtung. Die Einrichtung erstellt oder verbindet Ihr FastComments-Konto, fragt, ob das Konto in der EU gehostet wird, und kann bestehende WordPress-Kommentare hochladen. Die Schritte sind im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben.

Führen Sie die Einrichtung in der Live-Umgebung durch, die die aktuellen Kommentare der Seite enthält. Lesen Sie `Staging Environments and Domains`, bevor Sie auf einer Kinsta-Staging-Umgebung testen.

#### Netzwerkanforderungen

Alle vom Plugin ausgeführten Anfragen sind ausgehende HTTPS-Anfragen vom Kinsta-Server an `fastcomments.com` bzw. an `eu.fastcomments.com` für EU-Konten. Die REST-Routen des Plugins unter `/wp-json/fastcomments/v1/api/` werden von den Admin-Seiten des Plugins verwendet und erfordern einen Administrator. Es sind keine eingehenden Firewall-Regeln oder Änderungen an der Kinsta-Konfiguration erforderlich.