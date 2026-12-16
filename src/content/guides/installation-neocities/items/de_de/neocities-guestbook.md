Ein Gästebuch ist eine Seite mit einem einzelnen Kommentar-Thread, den Besucher signieren. Auf Neocities ist es eine separate HTML-Datei, die das FastComments-Widget enthält.

1. Klicken Sie im Neocities [Dashboard](https://neocities.org/dashboard) auf `New File`.
2. Geben Sie `guestbook.html` ein und klicken Sie auf `Create`.
3. Fahren Sie mit der Maus über `guestbook.html` und klicken Sie auf `Edit`.
4. Ersetzen Sie den Inhalt der Datei durch die folgende Seite.
5. Klicken Sie auf `Save`.

[inline-code-attrs-start title = 'Neocities-Gästebuch-Seite'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Die Seite wird unter `/guestbook` auf der Website veröffentlicht. Verlinken Sie sie von den anderen Seiten aus, zum Beispiel mit `<a href="/guestbook">Guestbook</a>`.

Der Code setzt drei Optionen:

- `urlId: 'guestbook'` gibt dem Thread eine feste Kennung. Die Einträge bleiben dem Gästebuch zugeordnet, wenn die Datei umbenannt oder verschoben wird.
- `defaultSortDirection: 'NF'` zeigt die neuesten Einträge zuerst an.
- `showLiveRightAway: true` fügt neue Einträge der Seite hinzu, sobald Besucher signieren. Ohne diese Option werden neue Einträge hinter einem Button wie „Show 2 New Comments" zurückgehalten. Siehe [Live-Kommentare sofort anzeigen](/guide-customizations-and-configuration.html#show-live-right-away).

Um das Gästebuch zu einer bestehenden Seite hinzuzufügen, fügen Sie nur das `<div>` und die beiden `<script>`-Tags in diese Seite ein.

Einträge werden über die Seite [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) im FastComments-Dashboard verwaltet. Um neue Einträge bis zur Freigabe zurückzuhalten, siehe [Wie Freigaben funktionieren](/guide-moderation.html#moderation-approvals).

Die Seite [Modern Guestbook](https://fastcomments.com/modern-guestbook) beschreibt, was ein FastComments-Gästebuch bietet, und zeigt denselben Code für andere Website-Plattformen.