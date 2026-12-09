Das FastComments-Widget wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgelistet sind. Fügen Sie jede Domain hinzu, auf der die Website geöffnet wird, einschließlich Produktions-, Staging- und Preview-Hostnames.

#### Preview-URLs

Eine App ohne primäre Domain wird im Preview-Modus über eine `*.pressdns.com`-Subdomain bereitgestellt, und das Caching ist auf Preview-URLs deaktiviert ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Um FastComments auf einer Preview-URL zu testen, fügen Sie diesen Hostname auf der Domain-Konfigurationsseite hinzu.

#### Staging-Sites

Eine Pagely-Staging-Site ist eine separate App mit eigener primärer Domain, typischerweise einer Subdomain wie `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Fügen Sie die Staging-Domain auf der Domain-Konfigurationsseite hinzu.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopiert sowohl die Dateien als auch die Datenbank, sodass eine von der Produktion geklonte Staging-Site die FastComments-Plugin-Einstellungen und das Token, das das Plugin mit Ihrem FastComments-Konto verbindet, beibehält. Die Staging-Site lädt dieselben Kommentar-Threads wie die Produktion, da das Plugin jeden Thread anhand der WordPress-Post-ID identifiziert.

Seit Version 3.20.0 erkennt das Plugin, dass die Site unter einer anderen Adresse läuft als der, mit der sie verbunden wurde. Es stoppt die Synchronisierung von Kommentaren und Benutzern auf dieser Site und zeigt im WordPress-Admin einen Hinweis mit drei Auswahlmöglichkeiten an:

- `This is a copy`: Die Synchronisierung bleibt aus und Kommentare sind auf dieser Site schreibgeschützt. Verwenden Sie dies für eine Staging-Site.
- `The site moved`: Die Verbindung wird auf diese Adresse umgezogen und die Synchronisierung wird hier fortgesetzt. Die Site unter der alten Adresse stoppt die Synchronisierung.
- `This is a new site`: Die Site wird von FastComments getrennt und die Einrichtung beginnt von vorn. Kommentare in WordPress bleiben erhalten.

Bis ein Administrator eine Auswahl trifft, können Besucher der Staging-Site weiterhin Kommentare posten, und diese Kommentare erscheinen auf der Produktions-Site. Die Ausnahme ist eine Site, bei der WordPress einen Umgebungstyp other als `production` meldet. Dort sind Kommentare schreibgeschützt, bis eine Auswahl getroffen wird. Wählen Sie `This is a copy` nach jedem Klonen auf eine neue Staging-Adresse.

Um eine Site unabhängig von ihrer Adresse pausiert zu halten, fügen Sie `define('FASTCOMMENTS_SAFE_MODE', true);` zu ihrer `wp-config.php` hinzu. Die Synchronisierung bleibt aus und Kommentare sind schreibgeschützt, bis die Zeile entfernt wird.

#### Domain-Aliase

Wenn die Site auf zusätzlichen Domains antwortet, die in Atomic unter dem `Domains`-Tab der App hinzugefügt wurden ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), wie z. B. `www.example.com`, fügen Sie jeden Alias ebenfalls auf der Domain-Konfigurationsseite hinzu.