1. Gehen Sie im Podpage-Dashboard zu `Pages` und öffnen Sie die benutzerdefinierte Seite, die Kommentare enthalten soll. Um eine neue Seite zu erstellen, gehen Sie zu `Pages` > `Add Custom Page` und geben Sie einen `Page Title` ein.
2. Klicken Sie im Inhaltseditor der Seite auf die Schaltfläche `<>`, um zur HTML-Quellansicht zu wechseln.
3. Fügen Sie den folgenden Code an der Stelle ein, an der die Kommentare erscheinen sollen, z. B. nach dem letzten Absatz der Seite:

[code-example-start config = {}; title = 'FastComments Podpage Code'; code-example-end]

4. Klicken Sie auf `Save`.
5. Betrachten Sie die Seite auf Ihrer Website, um zu bestätigen, dass das Kommentar-Widget erscheint.

Wenn Sie bei FastComments angemeldet sind, enthält der obige Snippet Ihre Tenant-ID. Wenn die Tenant-ID im Snippet `demo` lautet, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Wenn `Draft Mode` im Seiteneditor aktiviert ist, werden Änderungen an einer bestehenden Seite als Entwurf gespeichert. Klicken Sie auf `Publish`, um sie für Besucher sichtbar zu machen.

Der Snippet enthält sowohl das Element, in das das Widget gerendert wird, als auch das Skript, das es lädt. Es muss nichts zum Feld `Custom Javascript Code` der Seite oder zum sitewide-Panel `Custom Code` unter `Design` > `Advanced Design` hinzugefügt werden.