Kinsta speichert ganze Seiten auf Serverebene und, wenn Edge Caching aktiviert ist, zusätzlich im Netzwerk von Cloudflare. FastComments funktioniert mit beiden Caches ohne Ausschlüsse oder Cache-Regeln.

#### Anonyme Besucher

Das Plugin gibt ein `<div id="fastcomments-widget">`-Element und ein Skript aus, das von `cdn.fastcomments.com` geladen wird und `FastCommentsUI` aufruft. Kommentare werden im Browser des Besuchers geladen, nicht in das HTML gerendert. Für Besucher, die nicht in WordPress eingeloggt sind, identifiziert die Widget-Konfiguration auf der Seite nur den Beitrag, sodass dieselbe zwischengespeicherte Seite an alle ausgeliefert werden kann. Neue Kommentare erscheinen, ohne dass der Cache geleert werden muss.

#### Eingeloggte Benutzer und SSO

Wenn SSO im Plugin aktiviert ist, enthält das Seiten-HTML das SSO-Payload des eingeloggten WordPress-Benutzers. Kinsta liefert keine zwischengespeicherten Seiten an eingeloggte Benutzer aus:

- Der Server-Cache von Kinsta erkennt die WordPress-Cookies für eingeloggte Benutzer und umgeht den Cache für diese Anfragen ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching umgeht den Cache, wo immer ein Benutzer eingeloggt ist ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Das SSO-Payload eines Benutzers wird daher nie in einer zwischengespeicherten Seite gespeichert oder an einen anderen Besucher ausgeliefert. Die SSO-Einrichtung ist im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben.

#### Leeren des Caches

Leeren Sie den Cache nach der Installation, Konfiguration oder Entfernung des Plugins, damit zwischengespeicherte Seiten die Änderung übernehmen. Zwischengespeicherte Seiten laufen standardmäßig nach 24 Stunden ab.

- Gehen Sie in MyKinsta zu `Sites > sitename > Caching > Server Caching` und klicken Sie auf `Clear cache`. Wenn Edge Caching aktiviert ist, leeren Sie es auch unter `Caching > Edge Caching`, wodurch nur der Edge-Cache geleert wird.
- Klicken Sie im WordPress-Dashboard auf `Clear Caches` in der Admin-Leiste oder verwenden Sie die Seite `Kinsta Cache` in der linken Navigation. Beides wird vom Kinsta MU-Plugin bereitgestellt, das Kinsta auf seinen Websites installiert.
- Führen Sie mit WP-CLI über SSH `wp kinsta cache purge --all` aus.

Widget-Anpassungen, die im FastComments-Dashboard vorgenommen werden, erfordern kein Leeren des Caches, da das Widget sie im Browser lädt.