Diese Schritte gelten für Softr Classic Apps.

1. Öffne die App in Softr Studio und gehe zu der Seite, die Kommentare enthalten soll.
2. Füge einen Block hinzu und wähle `Static`, dann `Custom code`.
3. Öffne die Blockeinstellungen und füge den folgenden Code ein:

[code-example-start config = {}; title = 'FastComments Softr Code'; code-example-end]

Wenn du bei FastComments angemeldet bist, enthält der obige Snippet deine Tenant-ID. Wenn die Tenant-ID im Snippet `demo` lautet, melde dich an und lade diese Seite neu, oder ersetze `demo` durch deine Tenant-ID.

Klicke auf `Preview`, um die Seite zu prüfen, und veröffentliche dann die App.

Das Widget identifiziert den Kommentar-Thread anhand der Seiten-URL, daher kann derselbe Code zu mehreren statischen Seiten hinzugefügt werden und jede Seite hat ihren eigenen Thread. Für eine Seite, die einen Item Details Block enthält, verwende stattdessen den [Item Details](#softr-item-details) Code.