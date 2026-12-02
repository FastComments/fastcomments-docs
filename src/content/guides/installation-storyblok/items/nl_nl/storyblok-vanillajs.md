Frontends die HTML renderen vanuit een template, of die geen FastComments framework-bibliotheek gebruiken, kunnen de widget laden met het FastComments VanillaJS-script. De template schrijft de `uuid` van het verhaal in een `data-story-uuid`-attribuut op de widget-container, en het script geeft deze door aan de widget als `urlId`.

Voeg het volgende toe aan de template die een verhaal rendert, op de positie waar de reacties moeten verschijnen. Vervang `STORY_UUID` door de template-expressie die de `uuid` van het verhaal uitvoert.

[inline-code-attrs-start title = 'Storyblok FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant-ID. Vervang anders `demo` door je tenant-ID.

Voor accounts in de EU-regio: laad het script van `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het configuratieobject.

In een single-page application die verhalen in de browser ophaalt, geef `story.uuid` direct door aan `urlId` in plaats van het uit een attribuut te lezen. `@storyblok/api-client` ondersteunt huidige versies van Chrome, Edge, Firefox en Safari.

FastComments heeft ook bibliotheken voor andere frontend-frameworks. Elk van deze accepteert een `urlId`-optie die de verhaal-UUID op dezelfde manier in ontvangst neemt:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)