Copiez l'extrait suivant. Si le `tenantId` est `demo`, connectez-vous à votre compte FastComments et rechargez cette page pour que l'extrait contienne votre identifiant de tenant.

[inline-code-attrs-start title = 'Extrait de page FastComments pour LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ensuite :

1. Collez l'extrait dans le champ `Embeddable script` du sideform.
2. Cliquez sur `Update`.
3. Cliquez sur `Save` pour enregistrer la page.

LearnWorlds n'affiche les intégrations qu'après la mise à jour de la page ou lors de l'aperçu, la zone de commentaires peut donc ne pas apparaître dans l'éditeur avant cela.

L'extrait utilise le chemin de la page comme `urlId`, ainsi le même extrait peut être collé sur plusieurs pages et chaque page obtient son propre fil de commentaires.