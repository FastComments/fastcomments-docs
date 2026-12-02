PressCACHE ist Pagelys NGINX-basierter Seiten-Cache. Das FastComments-Widget wird im Browser des Besuchers gerendert: Das zwischengespeicherte HTML enthält ein `<div id="fastcomments-widget">`-Element und ein Skript, das von `cdn.fastcomments.com` geladen wird (`cdn-eu.fastcomments.com` für EU-Konten). Für Besucher, die nicht in WordPress angemeldet sind, identifiziert die Widget-Konfiguration auf der Seite nur den Beitrag, sodass dieselbe zwischengespeicherte Seite allen Besuchern ausgeliefert werden kann. Neue Kommentare erscheinen ohne Cache-Leerung.

#### Leeren des Caches nach der Aktivierung

Seiten, die vor der Aktivierung des Plugins zwischengespeichert wurden, enthalten noch den vorherigen Kommentarbereich des Themes. PressCACHE [leert relevante Seiten automatisch](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work), wenn ein Beitrag geändert oder veröffentlicht wird, aber die Aktivierung eines Plugins ändert keinen Beitrag. Leeren Sie alle zwischengespeicherten Seiten einmal nach Abschluss des FastComments-Setups, mit einer der Methoden in Pagelys [Anweisungen zum Leeren des Caches](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress-Admin: Klicken Sie auf `Pagely`, dann auf `App Dashboard` und drücken Sie `Purge All Caches + CDN`.
- Atomic Control Panel: Klicken Sie im linken Menü auf `Apps`, wählen Sie die App aus, klicken Sie auf das CDN-Symbol unter dem Namen der App und klicken Sie auf `Purge Cache`. Das Datum `Last Purged` wird auf die aktuelle Zeit aktualisiert.
- WP-CLI über SSH, aus dem Home-Verzeichnis der Website ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Pagely-Seiten-Cache und CDN leeren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Angemeldete Benutzer und SSO

Wenn die SSO-Option des Plugins aktiviert ist, enthält jede Seite eine SSO-Payload für den in WordPress angemeldeten Benutzer. PressCACHE liefert keine zwischengespeicherten Seiten an Besucher aus, die in WordPress angemeldet sind ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), sodass eine Seite, die die SSO-Payload eines Benutzers enthält, nicht an einen anderen Besucher ausgeliefert wird.

Pagely kann [benutzerdefinierte Cache-Keys](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules) einrichten, einschließlich eines Keys, der zwischengespeicherte Seiten an angemeldete Benutzer ausliefert. Verwenden Sie keine Regel, die Seiten für angemeldete Benutzer zwischenspeichert, während FastComments SSO aktiviert ist.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) liefert die statischen Assets der Website aus, wie CSS, JavaScript, Bilder und Schriftarten. Das FastComments-Skript und die API-Anfragen des Widgets gehen an die FastComments-Server und nicht an die Domain der Website, daher speichert PressCDN sie nicht zwischen.