Isti se kod koristi u oba graditelja i na svakoj stranici koja treba imati komentare:

[inline-code-attrs-start title = 'FastComments beehiiv kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan na [stranici koda računa](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentara

Kod koristi putanju stranice, na primjer `/community`, kao `urlId` koji identificira nit komentara. Parametri upita nisu dio putanje. Čitatelj koji slijedi poveznicu iz e-pošte s parametrima poput `utm_source` vidi istu nit kao čitatelj koji otvara stranicu izravno.

Ako se slug stranice promijeni, njezina se putanja mijenja i koristi se nova nit.

Ako se jedan FastComments račun koristi za više beehiiv web-lokacija, dodajte prefiks koji je različit za svaku web-lokaciju, na primjer `urlId: 'my-newsletter' + path`. Inače stranice s istom putanjom na obje web-lokacije dijele nit. Pogledajte [URL ID](/guide-customizations-and-configuration.html#url-id) za detalje.

#### Navigacija bez učitavanja stranice

beehiiv dokumentacija ne navodi hoće li objavljena web-lokacija učitavati novi dokument za svaku stranicu ili hoće li se skripte ponovno pokretati kada posjetitelj prelazi s jedne stranice na drugu. Kod provjerava putanju stranice dva puta u sekundi. Kada se putanja promijeni, uklanja widget i učitava nit za novu putanju.