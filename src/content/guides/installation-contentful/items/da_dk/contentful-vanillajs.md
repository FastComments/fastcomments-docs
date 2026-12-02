Frontends, der renderer HTML fra en skabelon, eller som ikke bruger et FastComments framework-bibliotek, kan indlæse widgetten med FastComments VanillaJS-scriptet. Skabelonen skriver entryens `sys.id` ind i en `data-entry-id`-attribut på widget-containeren, og scriptet sender den videre til widgetten som `urlId`.

Tilføj følgende til den skabelon, der renderer en entry, på det sted, hvor kommentarerne skal vises. Erstat `ENTRY_ID` med det skabelonudtryk, der udsender entryens `sys.id`.

[inline-code-attrs-start title = 'Contentful FastComments kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

For konti i EU-regionen skal scriptet indlæses fra `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`, og `region: 'eu'` skal tilføjes til konfigurationsobjektet.

I en single-page application, der henter entries i browseren med `contentful`-biblioteket, skal du sende `entry.sys.id` direkte til `urlId` i stedet for at læse den fra en attribut.

FastComments har også biblioteker til andre frontend-frameworks. Hvert af dem accepterer en `urlId`-indstilling, der tager entry-ID'et på samme måde:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)