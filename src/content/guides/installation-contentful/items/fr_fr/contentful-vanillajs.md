Les frontends qui génèrent du HTML à partir d'un template, ou qui n'utilisent pas une bibliothèque de framework FastComments, peuvent charger le widget avec le script FastComments VanillaJS. Le template écrit le `sys.id` de l'entrée dans un attribut `data-entry-id` sur le conteneur du widget, et le script le transmet au widget en tant que `urlId`.

Ajoutez ce qui suit au template qui affiche une entrée, à l'endroit où les commentaires doivent apparaître. Remplacez `ENTRY_ID` par l'expression du template qui affiche le `sys.id` de l'entrée.

[inline-code-attrs-start title = 'Code FastComments pour Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Pour les comptes de la région UE, chargez le script depuis `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet de configuration.

Dans une application monopage qui récupère les entrées dans le navigateur avec la bibliothèque `contentful`, passez `entry.sys.id` directement à `urlId` au lieu de le lire depuis un attribut.

FastComments propose également des bibliothèques pour d'autres frameworks frontend. Chacune d'elles accepte une option `urlId` qui prend l'ID de l'entrée de la même manière :

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)