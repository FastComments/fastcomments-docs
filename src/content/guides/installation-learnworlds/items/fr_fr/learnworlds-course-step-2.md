Copiez l'extrait suivant. Si le `tenantId` est `demo`, connectez-vous à votre compte FastComments et rechargez cette page pour que l'extrait contienne votre ID de locataire.

[inline-code-attrs-start title = 'Extrait de cours FastComments pour LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Changez cette valeur pour chaque activité Embed. Chaque valeur correspond à un fil de commentaires distinct.
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Avant de coller, modifiez la valeur de `threadId`. La valeur de `threadId` est transmise au widget en tant que `urlId`, qui identifie le fil de commentaires. Utilisez une valeur différente pour chaque activité Embed, par exemple `intro-course-lesson-1`. Deux activités avec la même valeur afficheront les mêmes commentaires. Voir [URL ID](/guide-customizations-and-configuration.html#url-id) pour plus de détails.

Collez l'extrait dans le champ de code de l'activité d'apprentissage Embed et cliquez sur `Save`.

L'extrait lit l'adresse et le titre de la page depuis la fenêtre de premier niveau du navigateur lorsque c'est possible, et depuis sa propre fenêtre sinon. Ces valeurs sont stockées avec chaque commentaire et utilisées pour les liens dans les notifications et le tableau de bord de modération.