Le Smart Snippet fonctionne sur les sites qui ajoutent DropInBlog via son intégration JS, avec le `Blog Script` et le `Blog Container` de `Code & Layout` dans DropInBlog. C'est la méthode recommandée, car DropInBlog place la section des commentaires directement après le contenu de l'article.

Un site qui utilise l'intégration JS peut plutôt ajouter le code FastComments sur sa propre page, à côté du code DropInBlog. Utilisez cette méthode lorsque la section des commentaires doit être placée en dehors du conteneur du blog, par exemple dans une partie de la mise en page que DropInBlog ne génère pas. N'utilisez pas les deux méthodes, sinon la section des commentaires serait ajoutée deux fois.

DropInBlog affiche la liste des articles et chaque article sur la même page, et ouvre un article en ajoutant `?p=` et le slug de l'article à l'adresse. Le code suivant ne charge la section des commentaires que lorsque l'adresse contient `?p=`, de sorte que la liste des articles et les pages de catégories n'en affichent pas. Si le blog utilise le SEO Supercharger de DropInBlog pour des URL d'articles propres, les adresses ne contiennent pas `?p=`, utilisez donc plutôt le Smart Snippet.

Collez le code dans le HTML de la page du blog, directement après le `Blog Container` :

[inline-code-attrs-start title = 'Intégration JS de DropInBlog avec FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

La première ligne est le `Blog Container` qui est déjà présent sur la page. Laissez le `Blog Script` de DropInBlog à son emplacement actuel.

Avec cette méthode, la section des commentaires apparaît sous tout ce que DropInBlog génère pour l'article, y compris le lien `Back to Blog` et les articles similaires. Pour l'afficher directement après le contenu de l'article, utilisez le Smart Snippet.