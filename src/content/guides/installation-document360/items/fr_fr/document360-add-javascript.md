1. Dans le portail de la base de connaissances, allez dans `Settings` > `Knowledge base site`.
2. Dans le volet de navigation de gauche, ouvrez `Site customization` et cliquez sur `Custom CSS & JavaScript`.
3. Sélectionnez l'onglet `JavaScript`.
4. Collez le code suivant. Si l'éditeur contient déjà du code, collez-le après le code existant.

[inline-code-attrs-start title = 'JavaScript FastComments pour Document360'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Le code de langue de la langue par défaut de votre base de connaissances.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Retournez false pour masquer les commentaires sur un article.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Seules les pages d'articles contiennent un élément d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Remplacez `demo` par votre ID de tenant, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Si la langue par défaut de votre base de connaissances n'est pas l'anglais, remplacez `en` par son code de langue.
7. Cliquez sur `Save`.

L'onglet `JavaScript` n'accepte que du JavaScript. N'ajoutez pas de balises `<script>` autour du code.

Si votre compte FastComments se trouve dans la région UE, chargez le script depuis `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet passé à `window.FastCommentsUI`.

Le code se comporte comme suit :

- Le script FastComments est chargé une seule fois. Document360 déclenche l'événement `articleload` chaque fois que le contenu d'un article est mis à jour, et `render` s'exécute à chaque événement.
- Lorsque le lecteur ouvre un autre article, le widget précédent est supprimé avec `destroy()` et un nouveau widget est créé pour le nouvel article.
- Le widget est placé à la fin de la zone de contenu principale, sous l'article, l'invite de feedback et les articles associés.
- La page d'accueil ne contient pas d'article, le widget n'y apparaît donc pas.

L'ID d'élément `main-content` et le nom d'élément `d360-article-content` proviennent du balisage des sites Document360 et ne sont pas décrits dans la documentation de Document360. Si le widget cesse d'apparaître après une mise à jour de Document360, vérifiez que les deux existent toujours sur une page d'article.