Copiez le code suivant dans la fenêtre contextuelle `Custom Code` :

[inline-code-attrs-start title = 'Extrait FastComments pour leçon Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Utilisez une valeur différente pour chaque leçon.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Un cadre cross-origin ne peut pas lire la page parente ; conservez les valeurs du cadre.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Si l'extrait contient `tenantId: 'demo'`, vous n'êtes pas connecté à FastComments. Connectez-vous et copiez à nouveau l'extrait, ou remplacez `demo` par votre ID de tenant.

### Définition de l'ID de leçon

Remplacez `my-course-lesson-1` par une valeur unique à la leçon, par exemple le nom du cours suivi du numéro de leçon. Chaque leçon qui utilise la même valeur affiche le même fil de commentaires.

L'extrait définit `urlId` explicitement au lieu de le dériver de l'adresse de la page. Cela permet de garder le fil de commentaires de chaque leçon séparé, que Teachable affiche le bloc Custom Code directement dans la page de la leçon ou dans un cadre. Les valeurs `url` et `pageTitle`, utilisées pour lier les commentaires dans les e-mails de notification et les outils de modération à la leçon, sont lues depuis la page de la leçon lorsque le navigateur le permet.

Une fois le code collé, cliquez sur `Save`.