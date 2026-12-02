Kopirajte sljedeći isječak. Ako je `tenantId` `demo`, prijavite se u svoj FastComments račun i ponovno učitajte ovu stranicu kako isječak sadrži vaš tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds isječak stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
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
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Zatim:

1. Zalijepite isječak u okvir `Embeddable script` u bočnom obrascu.
2. Kliknite `Update`.
3. Kliknite `Save` za spremanje stranice.

LearnWorlds prikazuje ugrađene elemente tek nakon što se stranica ažurira ili tijekom pregleda, pa područje s komentarima možda neće biti vidljivo u uređivaču do tada.

Isječak koristi putanju stranice kao `urlId`, pa isti isječak može biti zalijepljen na više stranica i svaka stranica dobiva svoju vlastitu nit komentara.