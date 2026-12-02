Frontends die HTML renderen vanuit een template, of die geen FastComments framework-bibliotheek gebruiken, kunnen de widget laden met het FastComments VanillaJS-script. De template schrijft de `sys.id` van het item weg in een `data-entry-id` attribuut op de widget-container, en het script geeft deze door aan de widget als `urlId`.

Voeg het volgende toe aan de template die een item rendert, op de positie waar de reacties moeten verschijnen. Vervang `ENTRY_ID` door de template-expressie die de `sys.id` van het item uitvoert.

[inline-code-attrs-start title = 'Contentful FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant-ID. Vervang anders `demo` door je tenant-ID.

Voor accounts in de EU-regio, laad het script van `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het configuratieobject.

In een single-page application die items in de browser ophaalt met de `contentful`-bibliotheek, geef `entry.sys.id` direct door aan `urlId` in plaats van het uit een attribuut te lezen.

FastComments heeft ook bibliotheken voor andere frontend-frameworks. Elk van deze accepteert een `urlId`-optie die de item-ID op dezelfde manier in ontvangst neemt:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)