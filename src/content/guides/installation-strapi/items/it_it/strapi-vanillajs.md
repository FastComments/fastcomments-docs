I frontend che non utilizzano React, come Astro, Nuxt o template renderizzati lato server, possono caricare il widget tramite lo script FastComments. Il template che renderizza la voce scrive il `documentId` della voce in un attributo `data-entry-id`, e lo script lo passa al widget come `urlId`:

[inline-code-attrs-start title = 'Codice FastComments per Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Sostituisci `ENTRY_DOCUMENT_ID` con l'espressione del template per il `documentId` della voce. Ad esempio, in un componente Astro l'attributo viene scritto come `data-entry-id={article.documentId}`, e in un template Vue come `:data-entry-id="article.documentId"`.

Se il tuo account FastComments si trova nella regione EU, carica lo script da `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto passato a `window.FastCommentsUI`.

FastComments fornisce anche librerie di componenti per altri framework, tra cui [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) e [Svelte](/guide-lib-svelte.html). Con queste librerie, passa il `documentId` come opzione `urlId` del widget dei commenti.