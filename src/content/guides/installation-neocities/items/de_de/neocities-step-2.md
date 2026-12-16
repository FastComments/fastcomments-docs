Fügen Sie den folgenden Code an der Stelle in die Datei ein, an der der Kommentarbereich erscheinen soll, zum Beispiel direkt vor dem schließenden `</body>`-Tag:

[inline-code-attrs-start title = 'Neocities FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der Snippet Ihre Tenant-ID anstelle von `demo`. Falls weiterhin `tenantId: 'demo'` angezeigt wird, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Das `<div>` ist der Container, in den das Widget gerendert wird. Um den Kommentarbereich an einer anderen Stelle der Seite zu platzieren, verschieben Sie das `<div>` und behalten Sie die beiden `<script>`-Tags danach bei.