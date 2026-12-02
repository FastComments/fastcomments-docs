Les frontends qui génèrent du HTML à partir d'un template, ou qui n'utilisent pas une bibliothèque de framework FastComments, peuvent charger le widget avec le script FastComments VanillaJS. Le template écrit le `uuid` de l'article dans un attribut `data-story-uuid` sur le conteneur du widget, et le script le transmet au widget en tant que `urlId`.

Ajoutez ce qui suit au template qui génère un article, à l'endroit où les commentaires doivent apparaître. Remplacez `STORY_UUID` par l'expression du template qui affiche le `uuid` de l'article.

[inline-code-attrs-start title = 'Code FastComments pour Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Pour les comptes dans la région UE, chargez le script depuis `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet de configuration.

Dans une application monopage (SPA) qui récupère les articles dans le navigateur, passez `story.uuid` directement à `urlId` au lieu de le lire depuis un attribut. `@storyblok/api-client` prend en charge les versions actuelles de Chrome, Edge, Firefox et Safari.

FastComments dispose également de bibliothèques pour d'autres frameworks frontend. Chacune d'elles accepte une option `urlId` qui prend l'UUID de l'article de la même manière :

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)