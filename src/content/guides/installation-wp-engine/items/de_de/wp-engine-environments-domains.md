Das FastComments-Widget wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgelistet sind. Fügen Sie jede Domain hinzu, auf der die Website geöffnet wird.

#### Umgebungs-Domains

Eine WP Engine-Website kann über Production-, Staging- und Development-Umgebungen verfügen. Jede Umgebung hat eine Standard-Domain im Format `environmentname.wpenginepowered.com` ([Sites und Umgebungen verwalten](https://wpengine.com/support/environments/)). Fügen Sie auf der Domain-Konfigurationsseite Folgendes hinzu:

- Die benutzerdefinierten Domains der Production-Umgebung, wie z. B. `example.com` und `www.example.com`.
- Die Domain `environmentname.wpenginepowered.com` jeder Staging- oder Development-Umgebung, in der das Plugin aktiv ist.
- Die Domain `environmentname.wpenginepowered.com` der Production-Umgebung, wenn die Website über diese Domain geöffnet wird, bevor eine benutzerdefinierte Domain darauf verweist.

#### Umgebungen kopieren

Eine Kopie, die mit `Push to` oder `Pull from` im User Portal erstellt wurde, enthält die Datenbank, wenn Sie `Full` oder `Custom` mit ausgewählten Datenbanktabellen wählen ([Eine Umgebung kopieren](https://wpengine.com/support/copy-site/)). Die Datenbank enthält die Einstellungen des FastComments-Plugins, sodass eine aus der Production-Umgebung kopierte Staging-Umgebung dasselbe FastComments-Konto verwendet und dieselben Kommentar-Threads lädt wie die Production-Umgebung, da das Plugin jeden Thread anhand der WordPress-Beitrags-ID identifiziert. Auf Staging gepostete Kommentare erscheinen auf der Production-Website. Entfernen Sie Testkommentare nach dem Testen über die FastComments-Moderationsseite.

Die kopierte Datenbank enthält auch das Token, das das Plugin mit FastComments verbindet, sodass die Kopie ihre eigene Kommentar-Synchronisierung mit demselben Konto durchführt. Deaktivieren Sie das Plugin in Staging- und Development-Umgebungen, wenn es nicht getestet wird. Durch die Deaktivierung wird das Token aus der Datenbank dieser Umgebung entfernt und die Synchronisierung dort gestoppt. Die Production-Website bleibt davon unberührt.

WP Engine-Konfigurationen wie Cache-Ausschlüsse werden nicht zwischen Umgebungen kopiert. Prüfen Sie den Schalter `Alternate cron` in jeder Umgebung separat.