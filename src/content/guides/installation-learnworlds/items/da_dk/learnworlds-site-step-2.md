Kopiér følgende kodestykke. Hvis `tenantId` er `demo`, skal du logge ind på din FastComments-konto og genindlæse denne side, så kodestykket indeholder dit tenant-ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds-sidekodestykke'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Derefter:

1. Indsæt kodestykket i feltet `Embeddable script` i sideformularen.
2. Klik på `Update`.
3. Klik på `Save` for at gemme siden.

LearnWorlds viser først indlejring, efter at siden er opdateret, eller når der forhåndsvises, så kommentarområdet vises muligvis ikke i editoren før da.

Kodestykket bruger sidens sti som `urlId`, så det samme kodestykke kan indsættes på flere sider, og hver side får sin egen kommentartråd.