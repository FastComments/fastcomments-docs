Kopiér følgende kode ind i `Custom Code`-popup'en:

[inline-code-attrs-start title = 'FastComments Teachable-lektions-snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Brug en anden værdi i hver lektion.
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
                // En cross-origin frame kan ikke læse den overordnede side; behold frame-værdierne.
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

Hvis snippet'en indeholder `tenantId: 'demo'`, er du ikke logget ind på FastComments. Log ind og kopiér snippet'en igen, eller erstat `demo` med dit tenant-ID.

### Indstilling af lektions-ID

Ændr `my-course-lesson-1` til en værdi, der er unik for lektionen, f.eks. kursusnavnet efterfulgt af lektionsnummeret. Hver lektion, der bruger samme værdi, viser samme kommentartråd.

Snippet'en sætter `urlId` eksplicit i stedet for at udlede den fra sidens adresse. Dette holder hver lektions kommentartråd adskilt, uanset om Teachable renderer Custom Code-blokken direkte på lektionssiden eller inde i en frame. Værdierne `url` og `pageTitle`, som bruges til at linke kommentarer i notifikations-e-mails og moderationsværktøjer tilbage til lektionen, læses fra lektionssiden, når browseren tillader det.

Når koden er indsat, skal du klikke på `Save`.