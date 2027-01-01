Samme kode bruges i begge builders og på alle sider, der skal have kommentarer:

[inline-code-attrs-start title = 'FastComments beehiiv-kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Erstat `demo` med dit tenant-ID, som vises på [account code-siden](https://fastcomments.com/auth/my-account/get-acct-code).

#### Kommentartråde

Koden bruger sidens sti, f.eks. `/community`, som `urlId`, der identificerer kommentartråden. Query-parametre er ikke en del af stien. En læser, der følger et link fra en e-mail med parametre som `utm_source`, ser samme tråd som en læser, der åbner siden direkte.

Hvis en sides slug ændres, ændres dens sti, og der bruges en ny tråd.

Hvis én FastComments-konto bruges til flere beehiiv-websites, tilføj et præfiks, der er forskelligt for hvert website, f.eks. `urlId: 'my-newsletter' + path`. Ellers deler sider med samme sti på begge websites en tråd. Se [URL ID](/guide-customizations-and-configuration.html#url-id) for detaljer.

#### Navigation uden sideindlæsning

beehiivs dokumentation oplyser ikke, om et publiceret website indlæser et nyt dokument for hver side, eller om scripts køres igen, når en besøgende bevæger sig mellem sider. Koden tjekker sidestien to gange i sekundet. Når stien ændres, fjerner den widget'en og indlæser tråden for den nye sti.