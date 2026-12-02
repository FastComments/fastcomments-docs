Frontends, der ikke bruger React, såsom Astro, Nuxt eller server-renderede skabeloner, kan indlæse widgetten med FastComments-scriptet. Skabelonen, der renderer entryet, skriver entryets `documentId` ind i en `data-entry-id`-attribut, og scriptet sender den videre til widgetten som `urlId`:

[inline-code-attrs-start title = 'Strapi FastComments-kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

Erstat `ENTRY_DOCUMENT_ID` med skabelonudtrykket for entryets `documentId`. For eksempel skrives attributten i en Astro-komponent som `data-entry-id={article.documentId}`, og i en Vue-skabelon som `:data-entry-id="article.documentId"`.

Hvis din FastComments-konto er i EU-regionen, skal du indlæse scriptet fra `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` og tilføje `region: 'eu'` til det objekt, der sendes til `window.FastCommentsUI`.

FastComments tilbyder også komponentbiblioteker til andre frameworks, herunder [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) og [Svelte](/guide-lib-svelte.html). Med disse biblioteker sender du `documentId` som `urlId`-indstillingen til kommentar-widgetten.