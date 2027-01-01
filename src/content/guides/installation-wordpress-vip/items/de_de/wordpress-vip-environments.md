Eine WordPress-VIP-Anwendung hat eine Produktionsumgebung und kann Nicht-Produktionsumgebungen haben. Jede neue Umgebung hat eine Convenience-Domain, eine Subdomain von `go-vip.net` oder `go-vip.co`. Eine Nicht-Produktionsumgebung kann ihre Convenience-Domain behalten oder eine benutzerdefinierte Domain verwenden. Eine Produktionsumgebung muss eine benutzerdefinierte Domain haben, um gestartet zu werden ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Data Sync

Ein Data Sync kopiert die vollständige Datenbank einer Umgebung in eine andere und ersetzt die Domains der Quellumgebung durch die der Zielumgebung ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Die Datenbank enthält die FastComments-Plugin-Einstellungen und das Token, das das Plugin mit Ihrem FastComments-Konto verbindet. Eine Umgebung, die aus der Produktion synchronisiert wurde, lädt dieselben Kommentar-Threads wie die Produktion, da das Plugin jeden Thread anhand der WordPress-Post-ID identifiziert.

Seit Version 3.20.0 erkennt das Plugin, dass die Website unter einer anderen Adresse läuft als der, mit der sie verbunden war. Diese Erkennung ist von der Domain-Ersetzung nicht betroffen. Das Plugin stoppt die Synchronisierung von Kommentaren und Benutzern in dieser Umgebung und zeigt einen Hinweis im WordPress-Admin mit drei Auswahlmöglichkeiten an:

- `This is a copy`: Die Synchronisierung bleibt aus und Kommentare sind in dieser Umgebung schreibgeschützt. Verwenden Sie dies für Nicht-Produktionsumgebungen.
- `The site moved`: Die Verbindung wechselt zu dieser Adresse und die Synchronisierung wird hier fortgesetzt. Die Website an der alten Adresse stoppt die Synchronisierung.
- `This is a new site`: Die Website wird von FastComments getrennt und die Einrichtung beginnt von vorne. Kommentare in WordPress bleiben erhalten.

Bevor eine Auswahl getroffen wird, sind Kommentare in Nicht-Produktionsumgebungen schreibgeschützt. `wp_get_environment_type()` gibt dort `development`, `staging` oder `local` zurück, und das Plugin macht Kommentare an einer geänderten Adresse in jedem Umgebungstyp außer `production` schreibgeschützt.

Die Auswahl wird in der Datenbank der Umgebung gespeichert. Der nächste Data Sync aus der Produktion überschreibt sie, und der Hinweis erscheint erneut.

#### Nicht-Produktionsumgebungen Schreibgeschützt Halten

Um FastComments in allen Nicht-Produktionsumgebungen anzuhalten, ohne nach jedem Data Sync eine Auswahl zu treffen, definieren Sie `FASTCOMMENTS_SAFE_MODE` in `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Wenn diese Konstante auf `true` gesetzt ist, ist die Synchronisierung aus, vorhandene Kommentare werden schreibgeschützt angezeigt, und der Hinweis ist nicht erforderlich. Die FastComments-Einrichtung kann in einer Umgebung, in der die Konstante `true` ist, nicht abgeschlossen werden.

#### Kommentieren in einer Nicht-Produktionsumgebung Testen

Um das Posten von Kommentaren zu testen, lassen Sie `FASTCOMMENTS_SAFE_MODE` in dieser Umgebung undefiniert. Wenn ihre Datenbank aus einer verbundenen Produktionsumgebung kopiert wurde, wählen Sie `This is a new site`. Führen Sie dann die Einrichtung durch und verbinden Sie die Umgebung mit einem separaten FastComments-Konto, damit Testkommentare nicht zu Produktions-Kommentar-Threads hinzugefügt werden.

#### Starten einer Website

Das Festlegen einer benutzerdefinierten Domain als primäre Domain im VIP Dashboard ersetzt die Convenience-Domain in der Datenbank. Wenn das Plugin verbunden wurde, während die Produktionsumgebung ihre Convenience-Domain verwendete, ist dies eine Adressänderung. Besucher können weiterhin Kommentare in der Produktionsumgebung posten, aber die Synchronisierung ist pausiert. Wählen Sie `The site moved` im WordPress-Admin, um sie fortzusetzen.