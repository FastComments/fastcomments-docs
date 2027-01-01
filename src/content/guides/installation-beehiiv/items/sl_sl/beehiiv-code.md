Enaka koda se uporablja v obeh graditeljih in na vsaki strani, ki naj ima komentarje:

[inline-code-attrs-start title = 'FastComments koda za beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Zamenjajte `demo` s svojim ID-jem najemnika, ki je prikazan na [strani kode računa](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentarjev

Koda uporablja pot strani, na primer `/community`, kot `urlId`, ki identificira nit komentarjev. Parametri poizvedbe niso del poti. Bralec, ki sledi povezavi iz e-pošte s parametri, kot je `utm_source`, vidi isto nit kot bralec, ki stran odpre neposredno.

Če se spremeni slug strani, se spremeni njena pot in uporabi se nova nit.

Če se en račun FastComments uporablja za več spletnih mest beehiiv, dodajte predpono, ki je drugačna za vsako spletno mesto, na primer `urlId: 'my-newsletter' + path`. Sicer strani z isto potjo na obeh spletnih mestih delijo nit. Podrobnosti glejte [URL ID](/guide-customizations-and-configuration.html#url-id).

#### Navigacija brez nalaganja strani

Dokumentacija beehiiv ne navaja, ali objavljeno spletno mesto naloži nov dokument za vsako stran, ali ali se skripti znova izvedejo, ko obiskovalec prehaja med stranmi. Koda dvakrat na sekundo preveri pot strani. Ko se pot spremeni, odstrani pripomoček in naloži nit za novo pot.