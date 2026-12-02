Öffne das Eintrags-Template und füge den folgenden Code an der Stelle ein, an der die Kommentare erscheinen sollen, in der Regel nach dem Eintragsinhalt.

[inline-code-attrs-start title = 'Craft CMS Eintrags-Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Ersetze `demo` durch deine Tenant-ID, die im [Code-Snippet in deinem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Wenn das Template ein Layout mit `{% extends %}` erweitert, platziere den Code innerhalb des `{% block %}`, der den Seiteninhalt ausgibt. Twig erlaubt es einem Template, das ein anderes Template erweitert, nicht, Inhalte außerhalb von Blöcken auszugeben.

Das Snippet verwendet diese Eintrags-Eigenschaften:

- `entry.id`: die Element-ID des Eintrags. Sie wird als [urlId](/guide-customizations-and-configuration.html#url-id) verwendet, damit der Thread am Eintrag hängen bleibt, wenn sich der Slug oder das `Entry URI Format` der Sektion ändert.
- `entry.url`: die vollständige URL des Eintrags. FastComments verwendet sie, um in Benachrichtigungs-E-Mails und auf der Moderationsseite auf den Eintrag zu verlinken.
- `entry.title`: der Titel des Eintrags, der mit dem Thread gespeichert wird, um ihn in Moderationswerkzeugen zu verwenden.

Der `e('js')`-Filter maskiert die Werte, sodass Anführungszeichen in einem Titel oder einer URL den JavaScript-String nicht zerstören.

Speichere das Template und lade einen Eintrag aus der Sektion. Das Kommentar-Widget erscheint an der Stelle, an der der Code eingefügt wurde.