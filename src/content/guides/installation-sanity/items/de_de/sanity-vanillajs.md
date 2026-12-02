Frontends, die nicht React verwenden, wie Astro, Nuxt oder serverseitig gerenderte Templates, können das Widget mit dem FastComments-Skript laden. Das Template, das den Beitrag rendert, schreibt die `_id` des Dokuments in ein `data-document-id`-Attribut, und das Skript übergibt es als `urlId` an das Widget:

[inline-code-attrs-start title = 'Sanity FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Snippet Ihre Tenant-ID. Andernfalls ersetzen Sie `demo` durch Ihre Tenant-ID.

Ersetzen Sie `SANITY_DOCUMENT_ID` durch den Template-Ausdruck für die veröffentlichte `_id` des Dokuments. In einer Astro-Komponente wird das Attribut beispielsweise als `data-document-id={post._id}` geschrieben, in einem Vue-Template als `:data-document-id="post._id"`.

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zum Objekt hinzu, das an `window.FastCommentsUI` übergeben wird.

FastComments bietet außerdem Komponentenbibliotheken für andere Frameworks an, darunter [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) und [Svelte](/guide-lib-svelte.html). Bei diesen Bibliotheken übergeben Sie die `_id` als `urlId`-Option des Kommentar-Widgets.