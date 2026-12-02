Kopiér følgende kodestykke. Hvis `tenantId` er `demo`, skal du logge ind på din FastComments-konto og genindlæse denne side, så kodestykket indeholder dit tenant-ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds Kursus Kodestykke'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Ændr denne værdi for hver Embed-aktivitet. Hver værdi er en separat kommentartråd.
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Inden du indsætter koden, skal du ændre `threadId`-værdien. `threadId`-værdien sendes til widgetten som `urlId`, som identificerer kommentartråden. Brug en anden værdi for hver Embed-aktivitet, f.eks. `intro-course-lesson-1`. To aktiviteter med samme værdi viser de samme kommentarer. Se [URL ID](/guide-customizations-and-configuration.html#url-id) for detaljer.

Indsæt kodestykket i kodefeltet for Embed-læringsaktiviteten, og klik på `Save`.

Kodestykket læser sidens adresse og titel fra det øverste browservindue, når det er muligt, og ellers fra sit eget vindue. Disse værdier gemmes sammen med hver kommentar og bruges til links i notifikationer og moderationsdashboardet.