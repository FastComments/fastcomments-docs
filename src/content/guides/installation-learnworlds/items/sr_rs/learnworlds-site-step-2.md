Копирајте следећи исечак. Ако је `tenantId` `demo`, пријавите се на свој FastComments налог и поново учитајте ову страницу како би исечак садржао ваш ID станара.

[inline-code-attrs-start title = 'FastComments LearnWorlds исечак странице'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Затим:

1. Налепите исечак у поље `Embeddable script` у бочној форми.
2. Кликните `Update`.
3. Кликните `Save` да сачувате страницу.

LearnWorlds приказује уграђене елементе тек након ажурирања странице или током прегледа, тако да област за коментаре можда неће бити видљива у уреднику до тада.

Исечак користи путању странице као `urlId`, тако да исти исечак може бити налепљен на више страница и свака страница добија своју тему коментара.