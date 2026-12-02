Kopirajte sledeći isečak. Ako je `tenantId` jednak `demo`, prijavite se na svoj FastComments nalog i osvežite ovu stranicu kako isečak sadrži vaš tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds isečak stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

1. Nalepite isečak u polje `Embeddable script` u bočnom obrascu.
2. Kliknite na `Update`.
3. Kliknite na `Save` da sačuvate stranicu.

LearnWorlds prikazuje ugrađene elemente tek nakon što se stranica ažurira ili tokom pregleda, pa oblast za komentare možda neće biti vidljiva u editoru do tada.

Isečak koristi putanju stranice kao `urlId`, tako da isti isečak može biti nalepljen na više stranica i svaka stranica dobija svoju nit komentara.