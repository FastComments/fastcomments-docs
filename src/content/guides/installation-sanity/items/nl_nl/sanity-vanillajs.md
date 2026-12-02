Frontends die React niet gebruiken, zoals Astro, Nuxt of server-rendered templates, kunnen de widget laden met het FastComments-script. De template die de post rendert schrijft de `_id` van het document in een `data-document-id` attribuut, en het script geeft deze door aan de widget als `urlId`:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Vervang `SANITY_DOCUMENT_ID` door de template-expressie voor de gepubliceerde `_id` van het document. In een Astro-component wordt het attribuut bijvoorbeeld geschreven als `data-document-id={post._id}`, en in een Vue-template als `:data-document-id="post._id"`.

Als je FastComments-account in de EU-regio staat, laad het script dan vanaf `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het object dat wordt doorgegeven aan `window.FastCommentsUI`.

FastComments biedt ook componentbibliotheken voor andere frameworks, waaronder [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) en [Svelte](/guide-lib-svelte.html). Geef bij deze bibliotheken de `_id` door als de `urlId`-optie van de comment-widget.