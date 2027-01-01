Der WordPress-VIP-Seitencache speichert `200`-Antworten standardmäßig für 30 Minuten ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Das FastComments-Widget wird im Browser des Besuchers gerendert: Das zwischengespeicherte HTML enthält ein `<div id="fastcomments-widget">`-Element und ein Skript, das von `cdn.fastcomments.com` geladen wird (`cdn-eu.fastcomments.com` für EU-Konten). Für Besucher, die nicht bei WordPress angemeldet sind, identifiziert die Widget-Konfiguration auf der Seite nur den Beitrag, sodass dieselbe zwischengespeicherte Seite allen von ihnen ausgeliefert werden kann. Neue Kommentare erscheinen, ohne den Cache zu leeren.

#### Angemeldete Benutzer und SSO

Wenn die SSO-Option des Plugins aktiviert ist, enthält jede Seite eine SSO-Payload für den angemeldeten WordPress-Benutzer. Anfragen angemeldeter WordPress-Benutzer umgehen den Seitencache, sodass eine Seite, die die SSO-Payload eines Benutzers enthält, nicht an einen anderen Besucher ausgeliefert wird.

Dieselbe Regel gilt für die Einrichtungsseite des Plugins und seine REST-API-Anfragen, die mit dem Login-Cookie des Administrators gesendet werden.

#### Leeren des Caches nach der Einrichtung

Seiten, die vor Abschluss der FastComments-Einrichtung zwischengespeichert wurden, enthalten den vorherigen Kommentarbereich des Themes, bis ihr Cache-Eintrag abläuft. Um bestimmte Seiten sofort zu aktualisieren, verwenden Sie eines der [Werkzeuge zum Leeren des Seitencaches](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress-Admin-Leiste: Öffnen Sie den Beitrag im angemeldeten Zustand und klicken Sie auf `Purge Page Cache`.
- WordPress-Admin: Gehen Sie zu `VIP > Purge Cache`, wählen Sie `Purge a specific URL` und geben Sie die vollständige URL ein.
- VIP-Dashboard: Wählen Sie die Umgebung aus, gehen Sie zu `Performance > Cache`, geben Sie bis zu 4.000 URLs ein (eine pro Zeile) und wählen Sie `Purge`.
- VIP-CLI: Übergeben Sie die URLs an `cache purge-url`:

[inline-code-attrs-start title = 'Beiträge mit VIP-CLI leeren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` bietet auch eine Option, um den Cache der gesamten Website zu leeren. WordPress VIP warnt, dass ein vollständiges Leeren zu vorübergehender Instabilität und Leistungsproblemen führen kann. Zwischengespeicherte Seiten werden auch ohne dies innerhalb von 30 Minuten aktualisiert.