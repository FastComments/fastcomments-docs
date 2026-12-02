Zoek in de theme-HTML het afsluitende `{/block:Posts}`-tag. Tumblr rendert alles tussen `{block:Posts}` en `{/block:Posts}` één keer per post. Plak de volgende code direct vóór `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Wanneer je bent ingelogd bij FastComments, bevat het fragment je tenant-ID in plaats van `demo`. Als er nog steeds `tenantId: 'demo'` staat, log dan in en herlaad deze pagina, of vervang `demo` door je tenant-ID.

Om het resultaat te controleren, klik je op `Update Preview`. Als je klaar bent, klik je op het pijltje terug en vervolgens op `Save`.

De code werkt als volgt:

- `{block:PermalinkPage}` rendert zijn inhoud alleen op permalinkpagina's van posts, zodat de widget niet wordt toegevoegd aan pagina's die meerdere posts tonen.
- `{PostID}` is de numerieke ID van de post en wordt gebruikt als `urlId`. De commentthread blijft aan de post gekoppeld als de permalink verandert.
- `{JSPermalink}` geeft de permalink van de post als JavaScript-string weer, inclusief de aanhalingstekens. Deze wordt opgeslagen als link naar de post in notificaties en moderatietools.

Om de widget ergens anders op de permalinkpagina te plaatsen, verplaats je de code naar een andere locatie binnen het `{block:Posts}`-blok.