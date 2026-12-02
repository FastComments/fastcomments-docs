Dans le code du thème, recherchez la balise `<data:post.body/>`. Blogger remplace cette balise par le contenu de chaque article. Collez le code suivant directement après :

[inline-code-attrs-start title = 'Code FastComments pour Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Lorsque vous êtes connecté à FastComments, le snippet contient votre ID de tenant à la place de `demo`. S'il affiche toujours `tenantId: 'demo'`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

Cliquez sur `Save` pour enregistrer le thème.

Le code fonctionne comme suit :

- `<b:if cond='data:blog.pageType == "item"'>` limite le widget aux pages d'article unique. Blogger signale un type de page `item` pour les pages d'articles, `index` pour la page d'accueil et `archive` pour les pages d'archives, de sorte que le widget n'est pas affiché sur les pages listant plusieurs articles.
- Les attributs `expr:` écrivent l'ID de l'article, le permalien et le titre dans l'élément conteneur. `data:post.id` est l'ID numérique de l'article et est utilisé comme `urlId`, de sorte que le fil de commentaires reste attaché à l'article si son permalien change. `data:post.url` est stocké comme lien vers l'article dans les notifications et les outils de modération.
- Les thèmes Blogger sont des documents XML. Les lignes `//<![CDATA[` et `//]]>` marquent le script comme données de caractères afin que l'analyseur du thème n'essaie pas de le lire comme du balisage.

Si le thème contient `<data:post.body/>` plus d'une fois, ajoutez le code après un seul d'entre eux. Le widget s'affiche dans le premier élément avec l'id `fastcomments-widget` de la page.

Ouvrez n'importe quel article publié pour confirmer que le widget de commentaires apparaît sous le contenu de l'article.