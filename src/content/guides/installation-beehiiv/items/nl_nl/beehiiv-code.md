Dezelfde code wordt gebruikt in beide builders, en op elke pagina die reacties moet bevatten:

[inline-code-attrs-start title = 'FastComments beehiiv Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Vervang `demo` door je tenant ID, die wordt getoond op de [account code pagina](https://fastcomments.com/auth/my-account/get-acct-code).

#### Reactiethreads

De code gebruikt het paginapad, bijvoorbeeld `/community`, als de `urlId` die de reactiethread identificeert. Queryparameters maken geen deel uit van het pad. Een lezer die via een link vanuit een e-mail met parameters zoals `utm_source` op de pagina terechtkomt, ziet dezelfde thread als een lezer die de pagina direct opent.

Als de slug van een pagina verandert, verandert het pad en wordt een nieuwe thread gebruikt.

Als één FastComments account voor meerdere beehiiv websites wordt gebruikt, voeg dan een prefix toe die per website verschillend is, bijvoorbeeld `urlId: 'my-newsletter' + path`. Anders delen pagina's met hetzelfde pad op beide websites één thread. Zie [URL ID](/guide-customizations-and-configuration.html#url-id) voor details.

#### Navigatie Zonder Paginalading

De documentatie van beehiiv vermeldt niet of een gepubliceerde website een nieuw document laadt voor elke pagina, of dat scripts opnieuw worden uitgevoerd wanneer een bezoeker tussen pagina's navigeert. De code controleert het paginapad twee keer per seconde. Wanneer het pad verandert, verwijdert het de widget en laadt het de thread voor het nieuwe pad.