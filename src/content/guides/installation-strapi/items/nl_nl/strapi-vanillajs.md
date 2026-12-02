Frontends die geen React gebruiken, zoals Astro, Nuxt of server-rendered templates, kunnen de widget laden met het FastComments-script. De template die de entry rendert, schrijft de `documentId` van de entry weg in een `data-entry-id` attribuut, en het script geeft deze door aan de widget als `urlId`:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande snippet je tenant ID. Vervang anders `demo` door je tenant ID.

Vervang `ENTRY_DOCUMENT_ID` door de template-expressie voor de `documentId` van de entry. In een Astro-component wordt het attribuut bijvoorbeeld geschreven als `data-entry-id={article.documentId}`, en in een Vue-template als `:data-entry-id="article.documentId"`.

Als je FastComments-account in de EU-regio staat, laad het script dan vanaf `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het object dat wordt doorgegeven aan `window.FastCommentsUI`.

FastComments biedt ook componentbibliotheken voor andere frameworks, waaronder [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) en [Svelte](/guide-lib-svelte.html). Geef bij deze bibliotheken de `documentId` door als de `urlId`-optie van de comment-widget.