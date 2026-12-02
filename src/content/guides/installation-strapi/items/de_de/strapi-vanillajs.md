Frontends, die nicht React verwenden, wie Astro, Nuxt oder serverseitig gerenderte Templates, können das Widget mit dem FastComments-Skript laden. Das Template, das den Eintrag rendert, schreibt die `documentId` des Eintrags in ein `data-entry-id`-Attribut, und das Skript übergibt sie als `urlId` an das Widget:

[inline-code-attrs-start title = 'Strapi FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Andernfalls ersetzen Sie `demo` durch Ihre Tenant-ID.

Ersetzen Sie `ENTRY_DOCUMENT_ID` durch den Template-Ausdruck für die `documentId` des Eintrags. In einer Astro-Komponente wird das Attribut beispielsweise als `data-entry-id={article.documentId}` geschrieben, in einem Vue-Template als `:data-entry-id="article.documentId"`.

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zu dem Objekt hinzu, das an `window.FastCommentsUI` übergeben wird.

FastComments bietet außerdem Komponentenbibliotheken für andere Frameworks an, darunter [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) und [Svelte](/guide-lib-svelte.html). Bei diesen Bibliotheken übergeben Sie die `documentId` als `urlId`-Option des Kommentar-Widgets.