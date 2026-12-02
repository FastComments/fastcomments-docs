Kopiere den folgenden Code in `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments Skript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Wenn du bei FastComments angemeldet bist, enthält der obige Snippet deine Tenant-ID. Ersetze andernfalls `demo` durch deine Tenant-ID.

Das Skript verhält sich wie folgt:

- `hexo.extend.injector.register` fügt das HTML vor dem schließenden `</body>`-Tag jeder generierten Seite ein.
- Das dritte Argument, `post`, beschränkt die Injektion auf Beitragsseiten, d. h. die Seiten, für die Hexos `is_post()`-Hilfsfunktion `true` ist. Start-, Archiv-, Kategorie-, Tag- und eigenständige Seiten erhalten das Widget nicht. Ein Beitrag, der in seinem Front-Matter ein anderes `layout` festlegt, wird stattdessen über diesen Layoutnamen statt über `post` abgeglichen.
- Der Widget-Container wird nach dem ersten `<article>`-Element auf der Seite platziert. Wenn das Theme kein `<article>`-Element verwendet, wird der Container am Ende des Seitenkörpers hinzugefügt.
- `urlId` wird auf den Pfad des Beitrags gesetzt, z. B. `/2026/01/15/hello-world/`. Der Kommentar-Thread eines Beitrags wird über diesen Pfad identifiziert, sodass derselbe Thread auf dem lokalen Vorschau-Server und auf der bereitgestellten Website geladen wird. Wenn du später die Einstellung `permalink` oder `root` in `_config.yml` änderst, ändern sich die Pfade und bestehende Threads werden ihren Beiträgen nicht mehr zugeordnet.

Injizierte Werte werden einmalig beim Start von Hexo generiert, daher liest der Code den Seitenpfad im Browser mit `window.location.pathname`, anstatt Template-Variablen wie `page.path` zu verwenden.