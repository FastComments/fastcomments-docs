Kopirajte naslednjo kodo v pojavno okno `Custom Code`:

[inline-code-attrs-start title = 'FastComments Teachable delček lekcije'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Uporabite drugačno vrednost v vsaki lekciji.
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
                // Okvir iz druge domene ne more prebrati starševske strani; obdržite vrednosti okvirja.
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

Če delček vsebuje `tenantId: 'demo'`, niste prijavljeni v FastComments. Prijavite se in znova kopirajte delček, ali pa zamenjajte `demo` z ID-jem svojega najemnika.

### Nastavitev ID-ja lekcije

Spremenite `my-course-lesson-1` v vrednost, ki je edinstvena za lekcijo, na primer ime tečaja, ki mu sledi številka lekcije. Vsaka lekcija, ki uporablja isto vrednost, prikazuje isto nit komentarjev.

Delček nastavi `urlId` izrecno, namesto da bi ga izpeljal iz naslova strani. Tako ostane nit komentarjev vsake lekcije ločena, ne glede na to, ali Teachable upodobi blok Custom Code neposredno na strani lekcije ali znotraj okvirja. Vrednosti `url` in `pageTitle`, ki se uporabljajo za povezovanje komentarjev v e-poštnih obvestilih in orodjih za moderiranje nazaj na lekcijo, se preberejo s strani lekcije, ko to brskalnik dovoli.

Ko je koda prilepljena, kliknite `Save`.