Frontendy, które nie używają React, takie jak Astro, Nuxt czy szablony renderowane po stronie serwera, mogą załadować widget za pomocą skryptu FastComments. Szablon renderujący wpis zapisuje `_id` dokumentu w atrybucie `data-document-id`, a skrypt przekazuje go do widgetu jako `urlId`:

[inline-code-attrs-start title = 'Kod Sanity FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Zastąp `SANITY_DOCUMENT_ID` wyrażeniem szablonu dla opublikowanego `_id` dokumentu. Na przykład w komponencie Astro atrybut zapisuje się jako `data-document-id={post._id}`, a w szablonie Vue jako `:data-document-id="post._id"`.

Jeśli Twoje konto FastComments znajduje się w regionie UE, załaduj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu przekazywanego do `window.FastCommentsUI`.

FastComments udostępnia również biblioteki komponentów dla innych frameworków, w tym [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). W przypadku tych bibliotek przekaż `_id` jako opcję `urlId` widgetu komentarzy.