Le même code est utilisé dans les deux constructeurs, et sur chaque page qui doit comporter des commentaires :

[inline-code-attrs-start title = 'Code FastComments pour beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Remplacez `demo` par votre ID de tenant, qui est affiché sur la [page du code de compte](https://fastcomments.com/auth/my-account/get-acct-code).

#### Fils de commentaires

Le code utilise le chemin de la page, par exemple `/community`, comme `urlId` qui identifie le fil de commentaires. Les paramètres de requête ne font pas partie du chemin. Un lecteur qui suit un lien depuis un e-mail avec des paramètres tels que `utm_source` voit le même fil qu'un lecteur qui ouvre la page directement.

Si le slug d'une page change, son chemin change et un nouveau fil est utilisé.

Si un compte FastComments est utilisé pour plusieurs sites web beehiiv, ajoutez un préfixe différent pour chaque site, par exemple `urlId: 'my-newsletter' + path`. Sinon, les pages avec le même chemin sur les deux sites partagent un fil. Voir [URL ID](/guide-customizations-and-configuration.html#url-id) pour plus de détails.

#### Navigation sans rechargement de page

La documentation de beehiiv ne précise pas si un site publié charge un nouveau document pour chaque page, ou si les scripts s'exécutent à nouveau lorsqu'un visiteur passe d'une page à l'autre. Le code vérifie le chemin de la page deux fois par seconde. Lorsque le chemin change, il supprime le widget et charge le fil pour le nouveau chemin.