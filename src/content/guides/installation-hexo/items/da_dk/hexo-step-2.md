Kopiér følgende kode ind i `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant ID. Ellers skal du erstatte `demo` med dit tenant ID.

Scriptet opfører sig som følger:

- `hexo.extend.injector.register` indsætter HTML'en før det afsluttende `</body>` tag på hver genereret side.
- Det tredje argument, `post`, begrænser injektionen til indlægssider, som er de sider, hvor Hexos `is_post()` hjælpefunktion er `true`. Forsiden, arkiv-, kategori-, tag- og selvstændige sider modtager ikke widgetten. Et indlæg, der angiver et andet `layout` i sin front-matter, matches i stedet med det layoutnavn i stedet for `post`.
- Widget-containeren placeres efter det første `<article>` element på siden. Hvis temaet ikke bruger et `<article>` element, tilføjes containeren i slutningen af sidens body.
- `urlId` sættes til indlæggets sti, for eksempel `/2026/01/15/hello-world/`. Kommentartråden for et indlæg identificeres ved denne sti, så den samme tråd indlæses både på den lokale preview-server og på det udrullede site. Hvis du senere ændrer indstillingen `permalink` eller `root` i `_config.yml`, ændres stierne, og eksisterende tråde matches ikke længere med deres indlæg.

Injicerede værdier genereres én gang, når Hexo starter, så koden læser sidestien i browseren med `window.location.pathname` i stedet for at bruge skabelonvariabler såsom `page.path`.