Kopirajte sljedeći isječak. Ako je `tenantId` `demo`, prijavite se u svoj FastComments račun i ponovno učitajte ovu stranicu kako isječak sadrži vaš tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds isječak za tečaj'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Promijenite ovu vrijednost za svaku Embed aktivnost. Svaka vrijednost je zasebna nit komentara.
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

Prije lijepljenja promijenite vrijednost `threadId`. Vrijednost `threadId` prosljeđuje se widgetu kao `urlId`, koji identificira nit komentara. Koristite različitu vrijednost za svaku Embed aktivnost, na primjer `intro-course-lesson-1`. Dvije aktivnosti s istom vrijednošću prikazuju iste komentare. Pogledajte [URL ID](/guide-customizations-and-configuration.html#url-id) za detalje.

Zalijepite isječak u polje za kod Embed aktivnosti učenja i kliknite `Save`.

Isječak čita adresu i naslov stranice iz prozora preglednika najviše razine kada može, a inače iz vlastitog prozora. Te se vrijednosti pohranjuju uz svaki komentar i koriste za poveznice u obavijestima i moderacijskoj nadzornoj ploči.