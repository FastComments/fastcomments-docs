Plak de volgende code in het bestand op de positie waar de commentarsectie thuishoort, bijvoorbeeld direct vóór de afsluitende `</body>` tag:

[inline-code-attrs-start title = 'Neocities FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Wanneer je bent ingelogd bij FastComments, bevat het fragment je tenant ID in plaats van `demo`. Als het nog steeds `tenantId: 'demo'` toont, log dan in en herlaad deze pagina, of vervang `demo` door je tenant ID.

De `<div>` is de container waarin de widget wordt gerenderd. Om de commentarsectie elders op de pagina te plaatsen, verplaats je de `<div>` en laat je de twee `<script>` tags erachter staan.