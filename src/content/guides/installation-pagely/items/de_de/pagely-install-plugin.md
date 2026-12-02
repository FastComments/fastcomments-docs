Gehen Sie in der WordPress-Verwaltung zu `Plugins > Add Plugin`, suchen Sie nach `FastComments`, klicken Sie auf `Install Now` und dann auf `Activate`. Das Plugin kann auch von [wordpress.org](https://wordpress.org/plugins/fastcomments/) heruntergeladen und über `Plugins > Add Plugin > Upload Plugin` hochgeladen werden.

Klicken Sie nach der Aktivierung im Verwaltungsmenü auf `FastComments`. Die Einrichtung fragt, ob sich Ihr Konto in der EU befindet, verbindet die Website mit einem FastComments-Konto und kann die vorhandenen WordPress-Kommentare der Website hochladen. Lassen Sie die Einrichtungsseite geöffnet, bis der Upload abgeschlossen ist. Jeder Einrichtungsschritt sowie Moderation, Benachrichtigungen und SSO werden im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben.

#### Pagely-Plugin-Richtlinien

FastComments ist nicht auf Pagelys [Liste der nicht zugelassenen Plugins](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [aktualisiert WordPress-Plugins automatisch](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), sodass neue Versionen des FastComments-Plugins ohne manuelle Updates installiert werden.

#### Netzwerkanforderungen

Die gesamte Kommunikation zwischen dem Plugin und FastComments erfolgt über ausgehendes HTTPS vom WordPress-Server zu `fastcomments.com` bzw. `eu.fastcomments.com` für EU-Konten. Kommentare werden durch das Abfragen (Polling) von FastComments durch den WordPress-Server zurück zu WordPress synchronisiert, sodass FastComments keine eingehenden Verbindungen zur Website öffnet. Pagely verlangt ein Support-Ticket und einen IP-Allowlist-Eintrag in seiner WAF nur für [eingehende Verbindungen von externen Systemen](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), daher ist für FastComments keine Anfrage an den Pagely-Support erforderlich.