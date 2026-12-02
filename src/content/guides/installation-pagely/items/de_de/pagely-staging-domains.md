Das FastComments-Widget wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgeführt sind. Fügen Sie jede Domain hinzu, auf der die Website geöffnet wird, einschließlich Production-, Staging- und Preview-Hostnames.

#### Preview-URLs

Eine App ohne primäre Domain wird im Preview-Modus über eine `*.pressdns.com`-Subdomain ausgeliefert, und das Caching ist auf Preview-URLs deaktiviert ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Um FastComments auf einer Preview-URL zu testen, fügen Sie diesen Hostnamen auf der Domain-Konfigurationsseite hinzu.

#### Staging-Sites

Eine Pagely-Staging-Site ist eine separate App mit eigener primärer Domain, typischerweise einer Subdomain wie `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Fügen Sie die Staging-Domain auf der Domain-Konfigurationsseite hinzu.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopiert sowohl die Dateien als auch die Datenbank, sodass eine von Production geklonte Staging-Site die FastComments-Plugin-Einstellungen beibehält. Die Staging-Site verwendet dann dasselbe FastComments-Konto und lädt dieselben Kommentar-Threads wie Production, da das Plugin jeden Thread anhand der WordPress-Post-ID identifiziert. Auf Staging gepostete Kommentare erscheinen auf der Production-Site. Entfernen Sie Testkommentare nach dem Testen über die FastComments-Moderationsseite.

Die kopierte Datenbank enthält auch das Token, das das Plugin mit FastComments verbindet, sodass die Staging-Site ihren eigenen Kommentar-Sync mit demselben Konto ausführt. Deaktivieren Sie das Plugin auf Staging, wenn es nicht getestet wird. Durch die Deaktivierung wird das Token aus der Staging-Datenbank entfernt und der Sync dort gestoppt. Die Production-Site bleibt davon unberührt.

#### Domain-Aliase

Wenn die Website auf zusätzlichen Domains antwortet, die in Atomic unter dem Tab `Domains` der App hinzugefügt wurden ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), wie z. B. `www.example.com`, fügen Sie auch jeden Alias auf der Domain-Konfigurationsseite hinzu.