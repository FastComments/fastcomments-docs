Copiez le code suivant dans `docs/javascripts/fastcomments.js` :

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Remplacez `demo` par votre ID de tenant, qui est affiché dans le [code snippet de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si votre compte est dans la région UE, remplacez l'adresse du script par `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet `config`.

#### Chargement instantané

Lorsque la fonctionnalité `navigation.instant` est activée, Material for MkDocs remplace le contenu de la page sans recharger la page, et exécute à nouveau les scripts présents dans le contenu remplacé. Le code FastComments se trouve dans un fichier séparé, en dehors du contenu remplacé, afin que la navigation instantanée ne l'exécute pas une seconde fois.

Material for MkDocs fournit l'observable `document$`, qui émet après le premier chargement de page et après chaque navigation instantanée. À chaque événement, le code supprime le widget de la page précédente et en crée un pour la nouvelle page. `embed-v2.min.js` est chargé une seule fois, sur la première page où les commentaires sont activés. Si `document$` n'est pas disponible, le code s'exécute lorsque la page est chargée.

#### Mode sombre

Material for MkDocs stocke le jeu de couleurs actif dans l'attribut `data-md-color-scheme` de l'élément `<body>`. Le code définit `hasDarkBackground` à partir de cet attribut et met à jour le widget lorsqu'un visiteur utilise le sélecteur de palette.

`slate` est le jeu de couleurs sombre du thème. Si votre site utilise un jeu de couleurs sombre personnalisé, remplacez `slate` dans la fonction `isDark` par le nom de ce jeu de couleurs.