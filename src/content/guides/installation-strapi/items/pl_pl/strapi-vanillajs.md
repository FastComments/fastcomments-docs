Frontendy, które nie używają React, takie jak Astro, Nuxt czy szablony renderowane po stronie serwera, mogą załadować widget za pomocą skryptu FastComments. Szablon renderujący wpis zapisuje `documentId` wpisu w atrybucie `data-entry-id`, a skrypt przekazuje go do widgetu jako `urlId`:

[inline-code-attrs-start title = 'Kod FastComments dla Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Zastąp `ENTRY_DOCUMENT_ID` wyrażeniem szablonu dla `documentId` wpisu. Na przykład w komponencie Astro atrybut jest zapisany jako `data-entry-id={article.documentId}`, a w szablonie Vue jako `:data-entry-id="article.documentId"`.

Jeśli Twoje konto FastComments znajduje się w regionie UE, załaduj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu przekazywanego do `window.FastCommentsUI`.

FastComments udostępnia również biblioteki komponentów dla innych frameworków, w tym [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). W przypadku tych bibliotek przekaż `documentId` jako opcję `urlId` widgetu komentarzy.