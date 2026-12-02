Kopieer de volgende code naar de `Custom Code` popup:

[inline-code-attrs-start title = 'FastComments Teachable Les Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Gebruik in elke les een andere waarde.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Een cross-origin frame kan de bovenliggende pagina niet uitlezen; behoud de waarden van het frame.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Als het snippet `tenantId: 'demo'` bevat, ben je niet ingelogd bij FastComments. Log in en kopieer het snippet opnieuw, of vervang `demo` door je tenant ID.

### De Les ID Instellen

Wijzig `my-course-lesson-1` in een waarde die uniek is voor de les, zoals de cursusnaam gevolgd door het lesnummer. Elke les die dezelfde waarde gebruikt, toont dezelfde commentaardraad.

Het snippet stelt `urlId` expliciet in in plaats van deze af te leiden van het pagina-adres. Zo blijft de commentaardraad van elke les gescheiden, ongeacht of Teachable het Custom Code blok direct in de lespagina of binnen een frame rendert. De waarden `url` en `pageTitle`, die worden gebruikt om opmerkingen in notificatie-e-mails en moderatietools terug te koppelen naar de les, worden van de lespagina gelezen wanneer de browser dit toestaat.

Zodra de code is geplakt, klik je op `Save`.