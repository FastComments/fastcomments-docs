Das FastComments-Widget wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgeführt sind. Fügen Sie jede Domain hinzu, auf der die Website geöffnet wird.

#### Umgebungs-Domains

Eine WP-Engine-Site kann über Production-, Staging- und Development-Umgebungen verfügen. Jede Umgebung hat eine Standard-Domain im Format `environmentname.wpenginepowered.com` ([Sites und Umgebungen verwalten](https://wpengine.com/support/environments/)). Fügen Sie Folgendes auf der Domain-Konfigurationsseite hinzu:

- Die benutzerdefinierten Domains der Production-Umgebung, wie z. B. `example.com` und `www.example.com`.
- Die Domain `environmentname.wpenginepowered.com` jeder Staging- oder Development-Umgebung, in der das Plugin aktiv ist.
- Die Domain `environmentname.wpenginepowered.com` der Production-Umgebung, wenn die Website auf dieser Domain geöffnet wird, bevor eine benutzerdefinierte Domain darauf verweist.

#### Umgebungen kopieren

Eine Kopie, die mit `Push to` oder `Pull from` im User Portal erstellt wurde, enthält die Datenbank, wenn Sie `Full` oder `Custom` mit ausgewählten Datenbanktabellen wählen ([Eine Umgebung kopieren](https://wpengine.com/support/copy-site/)). Die Datenbank enthält die FastComments-Plugin-Einstellungen und das Token, das das Plugin mit Ihrem FastComments-Konto verbindet. Eine aus der Production-Umgebung kopierte Staging-Umgebung lädt dieselben Kommentar-Threads wie die Production-Umgebung, da das Plugin jeden Thread anhand der WordPress-Beitrags-ID identifiziert.

Seit Version 3.20.0 erkennt das Plugin, dass die Website unter einer anderen Adresse läuft als der, mit der sie verbunden wurde. Es stoppt die Synchronisierung von Kommentaren und Benutzern in dieser Umgebung und zeigt einen Hinweis im WordPress-Admin mit drei Auswahlmöglichkeiten an:

- `This is a copy`: Die Synchronisierung bleibt ausgeschaltet und Kommentare sind in dieser Umgebung schreibgeschützt. Verwenden Sie dies für Staging- und Development-Umgebungen.
- `The site moved`: Die Verbindung wird auf diese Adresse übertragen und die Synchronisierung wird hier fortgesetzt. Die Website unter der alten Adresse stoppt die Synchronisierung.
- `This is a new site`: Die Website wird von FastComments getrennt und die Einrichtung beginnt von vorn. Kommentare in WordPress bleiben erhalten.

Bis ein Administrator eine Auswahl trifft, können Besucher der Kopie weiterhin Kommentare posten, und diese Kommentare erscheinen auf der Production-Site. Die Ausnahme ist eine Umgebung, in der WordPress einen Umgebungstyp meldet, der nicht `production` ist. Kommentare sind dort schreibgeschützt, bis eine Auswahl getroffen wird. Wählen Sie `This is a copy`, wenn Sie die Production-Umgebung zum ersten Mal in eine Umgebung kopieren.

Die Änderung der WordPress-Adresse der Production-Umgebung von ihrer Domain `environmentname.wpenginepowered.com` auf eine benutzerdefinierte Domain, nachdem das Plugin verbunden wurde, ist ebenfalls eine Adressänderung. Kommentare funktionieren auf einer Production-Umgebung in der Zwischenzeit weiterhin. Wählen Sie `The site moved`, um die Synchronisierung fortzusetzen.

Um eine Umgebung unabhängig von ihrer Adresse zu pausieren, fügen Sie `define('FASTCOMMENTS_SAFE_MODE', true);` zu deren `wp-config.php` hinzu. Die Synchronisierung bleibt ausgeschaltet und Kommentare sind schreibgeschützt, bis die Zeile entfernt wird.

WP-Engine-Konfigurationen wie Cache-Ausschlüsse werden nicht zwischen Umgebungen kopiert. Prüfen Sie den `Alternate cron`-Schalter in jeder Umgebung separat.