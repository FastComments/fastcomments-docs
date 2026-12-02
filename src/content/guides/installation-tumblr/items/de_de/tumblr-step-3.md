Suchen Sie im Theme-HTML das schließende Tag `{/block:Posts}`. Tumblr rendert alles zwischen `{block:Posts}` und `{/block:Posts}` einmal für jeden Beitrag. Fügen Sie den folgenden Code direkt vor `{/block:Posts}` ein:

[inline-code-attrs-start title = 'Tumblr FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der Snippet Ihre Tenant-ID anstelle von `demo`. Wenn er weiterhin `tenantId: 'demo'` anzeigt, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Um das Ergebnis zu prüfen, klicken Sie auf `Update Preview`. Wenn Sie fertig sind, klicken Sie auf den Zurück-Pfeil und dann auf `Save`.

Der Code funktioniert wie folgt:

- `{block:PermalinkPage}` rendert seinen Inhalt nur auf Permalink-Seiten von Beiträgen, sodass das Widget nicht zu Seiten hinzugefügt wird, die mehrere Beiträge auflisten.
- `{PostID}` ist die numerische ID des Beitrags und wird als `urlId` verwendet. Der Kommentar-Thread bleibt dem Beitrag zugeordnet, wenn sich sein Permalink ändert.
- `{JSPermalink}` gibt den Permalink des Beitrags als JavaScript-String aus, einschließlich der Anführungszeichen. Er wird als Link zum Beitrag in Benachrichtigungen und Moderations-Tools gespeichert.

Um das Widget an einer anderen Stelle auf der Permalink-Seite zu positionieren, verschieben Sie den Code an eine andere Position innerhalb des `{block:Posts}`-Blocks.