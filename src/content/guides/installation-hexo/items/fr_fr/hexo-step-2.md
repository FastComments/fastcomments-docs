Copiez le code suivant dans `scripts/fastcomments.js` :

[inline-code-attrs-start title = 'Script Hexo FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Si vous êtes connecté à FastComments, le snippet ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Le script se comporte comme suit :

- `hexo.extend.injector.register` insère le HTML avant la balise de fermeture `</body>` de chaque page générée.
- Le troisième argument, `post`, limite l'injection aux pages d'articles, c'est-à-dire les pages où le helper `is_post()` de Hexo vaut `true`. Les pages d'accueil, d'archives, de catégories, de tags et les pages autonomes ne reçoivent pas le widget. Un article qui définit un `layout` différent dans son front-matter est identifié par ce nom de layout plutôt que par `post`.
- Le conteneur du widget est placé après le premier élément `<article>` de la page. Si le thème n'utilise pas d'élément `<article>`, le conteneur est ajouté à la fin du corps de la page.
- `urlId` est défini sur le chemin de l'article, par exemple `/2026/01/15/hello-world/`. Le fil de commentaires d'un article est identifié par ce chemin, de sorte que le même fil se charge sur le serveur de prévisualisation local et sur le site déployé. Si vous modifiez ultérieurement les paramètres `permalink` ou `root` dans `_config.yml`, les chemins changent et les fils existants ne correspondent plus à leurs articles.

Les valeurs injectées sont générées une seule fois au démarrage de Hexo, c'est pourquoi le code lit le chemin de la page dans le navigateur avec `window.location.pathname` au lieu d'utiliser des variables de template telles que `page.path`.