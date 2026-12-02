Frontends, der renderer HTML fra en skabelon, eller som ikke bruger et FastComments framework-bibliotek, kan indlæse widgetten med FastComments VanillaJS-scriptet. Skabelonen skriver historiens `uuid` ind i en `data-story-uuid`-attribut på widget-containeren, og scriptet sender den videre til widgetten som `urlId`.

Tilføj følgende til den skabelon, der renderer en historie, på det sted, hvor kommentarerne skal vises. Erstat `STORY_UUID` med det skabelonudtryk, der udsender historiens `uuid`.

[inline-code-attrs-start title = 'Storyblok FastComments-kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

For konti i EU-regionen skal scriptet indlæses fra `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`, og `region: 'eu'` skal tilføjes til konfigurationsobjektet.

I en single-page application, der henter historier i browseren, kan du sende `story.uuid` direkte til `urlId` i stedet for at læse den fra en attribut. `@storyblok/api-client` understøtter aktuelle versioner af Chrome, Edge, Firefox og Safari.

FastComments har også biblioteker til andre frontend-frameworks. Hvert af dem accepterer en `urlId`-indstilling, der på samme måde tager historiens UUID:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)