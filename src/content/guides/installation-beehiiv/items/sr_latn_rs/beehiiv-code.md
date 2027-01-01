Isti kod se koristi u oba buildera, i na svakoj stranici koja treba da ima komentare:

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

Zamenite `demo` svojim tenant ID-jem, koji je prikazan na [stranici koda naloga](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentara

Koristi putanju stranice, na primer `/community`, kao `urlId` koji identifikuje nit komentara. Parametri upita nisu deo putanje. Čitalac koji prati link iz e-pošte sa parametrima poput `utm_source` vidi istu nit kao čitalac koji otvara stranicu direktno.

Ako se slug stranice promeni, njena putanja se menja i koristi se nova nit.

Ako se jedan FastComments nalog koristi za više beehiiv sajtova, dodajte prefiks koji je različit za svaki sajt, na primer `urlId: 'my-newsletter' + path`. Inače, stranice sa istom putanjom na oba sajta dele nit. Pogledajte [URL ID](/guide-customizations-and-configuration.html#url-id) za detalje.

#### Navigacija bez učitavanja stranice

beehiiv dokumentacija ne navodi da li objavljeni sajt učitava novi dokument za svaku stranicu, niti da li se skripte ponovo izvršavaju kada posetilac prelazi sa stranice na stranicu. Kod proverava putanju stranice dva puta u sekundi. Kada se putanja promeni, uklanja vidžet i učitava nit za novu putanju.