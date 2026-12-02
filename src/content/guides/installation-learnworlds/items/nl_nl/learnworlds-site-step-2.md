Kopieer het volgende fragment. Als de `tenantId` `demo` is, log dan in op je FastComments-account en herlaad deze pagina zodat het fragment jouw tenant-ID bevat.

[inline-code-attrs-start title = 'FastComments LearnWorlds Paginafragment'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Vervolgens:

1. Plak het fragment in het veld `Embeddable script` in de sideform.
2. Klik op `Update`.
3. Klik op `Save` om de pagina op te slaan.

LearnWorlds rendert embeds pas nadat de pagina is bijgewerkt of wanneer je een voorbeeld bekijkt, dus het commentaargedeelte verschijnt mogelijk pas dan in de editor.

Het fragment gebruikt het paginapad als `urlId`, waardoor hetzelfde fragment op meerdere pagina's geplakt kan worden en elke pagina zijn eigen commentaardraad krijgt.