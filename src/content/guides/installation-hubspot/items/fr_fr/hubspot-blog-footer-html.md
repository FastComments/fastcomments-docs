L'onglet `Templates` des paramètres du blog contient les sections `Header HTML` et `Footer HTML`. HubSpot génère le Footer HTML via la variable HubL `standard_footer_includes`, que les modèles de pages et de blogs doivent placer avant la balise de fermeture `</body>`. Le code ajouté à cet endroit s'exécute sur chaque article sans avoir à modifier le modèle d'article de blog.

1. Dans votre compte HubSpot, cliquez sur l'icône des paramètres dans la barre de navigation supérieure.
2. Dans la barre latérale gauche, allez dans `Content` > `Blog`.
3. Si le compte possède plusieurs blogs, sélectionnez le blog dans le menu déroulant `Current view`.
4. Cliquez sur l'onglet `Templates`.
5. Sélectionnez `Use custom header/footer HTML for blog posts`. Sans cette option, le Footer HTML s'applique également à la page de liste des articles, qui afficherait alors son propre fil de commentaires.
6. Collez le snippet ci-dessous dans le footer HTML des articles de blog.
7. Cliquez sur `Save` en bas à gauche.

[inline-code-attrs-start title = 'Snippet HTML de footer pour blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Le widget est inséré après le premier élément correspondant à ce sélecteur.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Remplacez `demo` par votre ID de tenant, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Le script place le widget après le premier élément `<article>` de la page. Si votre modèle d'article de blog n'encapsule pas l'article dans un élément `<article>`, définissez `afterSelector` sur un sélecteur CSS correspondant à l'élément après lequel les commentaires doivent apparaître, comme le conteneur du corps de l'article. Si aucun élément ne correspond, le widget est ajouté à la fin de l'élément `<main>`, ou à la fin de la page s'il n'y a pas d'élément `<main>`.

Si un élément avec l'ID `fastcomments-widget` existe déjà sur la page, le script affiche le widget dans cet élément à la place.

`urlId` est défini sur le chemin de la page, de sorte que chaque article possède son propre fil de commentaires, et que les paramètres de requête ou un domaine différent ne créent pas de fil séparé. Modifier le slug de l'URL d'un article change son chemin, ce qui démarre un nouveau fil vide pour cet article. La méthode du [modèle d'article de blog codé](#hubspot-blog-post-template) identifie les fils par ID d'article à la place.