Kopirajte sljedeći kod u `Custom Code` skočni prozor:

[inline-code-attrs-start title = 'FastComments Teachable isječak lekcije'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Use a different value in each lesson.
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
                // A cross-origin frame cannot read the parent page; keep the frame's values.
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

Ako isječak sadrži `tenantId: 'demo'`, niste prijavljeni u FastComments. Prijavite se i ponovno kopirajte isječak ili zamijenite `demo` svojim ID-om klijenta (tenant ID).

### Postavljanje ID-a lekcije

Promijenite `my-course-lesson-1` u vrijednost koja je jedinstvena za lekciju, npr. naziv tečaja nakon kojeg slijedi broj lekcije. Svaka lekcija koja koristi istu vrijednost prikazuje istu nit komentara.

Isječak eksplicitno postavlja `urlId` umjesto da ga izvodi iz adrese stranice. Time se nit komentara svake lekcije održava odvojenom bez obzira na to prikazuje li Teachable blok Custom Code izravno na stranici lekcije ili unutar okvira. Vrijednosti `url` i `pageTitle`, koje se koriste za povezivanje komentara u e-porukama s obavijestima i alatima za moderaciju s lekcijom, čitaju se sa stranice lekcije kada to preglednik dopušta.

Nakon što je kod zalijepljen, kliknite `Save`.