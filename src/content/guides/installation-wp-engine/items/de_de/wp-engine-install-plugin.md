Rufen Sie im WordPress-Admin `Plugins > Add Plugin` auf, suchen Sie nach `FastComments`, klicken Sie auf `Install Now` und anschließend auf `Activate`. Das Plugin kann auch von [wordpress.org](https://wordpress.org/plugins/fastcomments/) heruntergeladen und über `Plugins > Add Plugin > Upload Plugin` hochgeladen werden.

Klicken Sie nach der Aktivierung im Admin-Menü auf `FastComments`. Das Setup fragt, ob sich Ihr Konto in der EU befindet, verbindet die Website mit einem FastComments-Konto und kann die vorhandenen WordPress-Kommentare der Website hochladen. Lassen Sie die Setup-Seite geöffnet, bis der Upload abgeschlossen ist. Jeder Setup-Schritt sowie Moderation, Benachrichtigungen und SSO werden im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben.

#### WP Engine Plugin-Richtlinien

FastComments ist nicht auf WP Engines [Liste unzulässiger Plugins](https://wpengine.com/support/disallowed-plugins/) enthalten. WP Engine gibt an, dass diese Liste die einzige verbindliche Quelle für unzulässige Plugins ist.

#### Netzwerkanforderungen

Die gesamte Kommunikation zwischen dem Plugin und FastComments erfolgt über ausgehendes HTTPS vom WordPress-Server zu `fastcomments.com` bzw. `eu.fastcomments.com` für EU-Konten. Kommentare werden durch Polling des WordPress-Servers bei FastComments zurück zu WordPress synchronisiert, sodass FastComments keine eingehenden Verbindungen zur Website öffnet.

Die Setup-Seite des Plugins ruft admin-exklusive REST-API-Routen auf der Website unter `/wp-json/fastcomments/v1/api/` auf, angefordert als `/index.php?rest_route=/fastcomments/v1/api/...`. Diese Routen akzeptieren nur Anfragen von angemeldeten Administratoren.