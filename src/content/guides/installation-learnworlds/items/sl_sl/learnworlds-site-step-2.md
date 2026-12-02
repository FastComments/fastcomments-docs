Kopirajte naslednji izrezek. Če je `tenantId` `demo`, se prijavite v svoj FastComments račun in ponovno naložite to stran, da izrezek vsebuje vaš ID najemnika.

[inline-code-attrs-start title = 'Izrezek za stran FastComments LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Nato:

1. Prilepite izrezek v polje `Embeddable script` v stranski obliki.
2. Kliknite `Update`.
3. Kliknite `Save`, da shranite stran.

LearnWorlds prikaže vdelave šele, ko je stran posodobljena ali med predogledom, zato območje za komentarje v urejevalniku do takrat morda ne bo vidno.

Izrezek uporablja pot strani kot `urlId`, zato lahko isti izrezek prilepite na več strani in vsaka stran dobi svojo nit komentarjev.