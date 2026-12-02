Kopirajte sledeći kod u `Custom Code` iskačući prozor:

[inline-code-attrs-start title = 'FastComments Teachable Lesson Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ako isječak sadrži `tenantId: 'demo'`, niste prijavljeni na FastComments. Prijavite se i ponovo kopirajte isječak, ili zamenite `demo` svojim tenant ID-om.

### Podešavanje ID-a lekcije

Promenite `my-course-lesson-1` u vrednost koja je jedinstvena za lekciju, na primer ime kursa praćeno brojem lekcije. Svaka lekcija koja koristi istu vrednost prikazuje isti thread komentara.

Isječak eksplicitno postavlja `urlId` umesto da ga izvodi iz adrese stranice. Ovo održava thread komentara svake lekcije odvojenim bez obzira na to da li Teachable prikazuje Custom Code blok direktno na stranici lekcije ili unutar frejma. Vrednosti `url` i `pageTitle`, koje se koriste za povezivanje komentara u e-porukama sa obaveštenjima i alatima za moderaciju nazad sa lekcijom, čitaju se sa stranice lekcije kada to pregledač dozvoljava.

Kada se kod nalepi, kliknite na `Save`.