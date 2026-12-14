Il existe quelques endpoints pour obtenir les décomptes, selon ce que vous souhaitez et selon que vous voulez les obtenir depuis un navigateur, un serveur, ou en utilisant le
SDK de l'API.

## Décomptes publics de commentaires

Vous pouvez obtenir les décomptes publics de commentaires en utilisant les widgets ci-dessus ou les API qu'ils utilisent. Ces API restent inchangées depuis 2019 et
ne changeront jamais.

[inline-code-attrs-start title = 'Endpoint de décompte unique'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Ceci renvoie une structure comme :

[inline-code-attrs-start title = 'Réponse de l\'endpoint de décompte unique'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

La propriété `postfix` est toujours incluse.

[inline-code-attrs-start title = 'Endpoint de décompte en masse'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Ceci renvoie une structure comme :

[inline-code-attrs-start title = 'Réponse de l\'endpoint de décompte en masse'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

L'objet `counts` n'est renseigné que pour les pages ayant des décomptes, donc traitez un `urlId` absent de `counts` comme zéro commentaire. Chaque clé dans `counts` est le `urlId` exactement tel que vous l'avez envoyé. La map `translations` est toujours présente car elle est utilisée par le widget.

Vous pouvez demander jusqu'à 2 000 `urlIds` par appel. Les requêtes avec un nombre supérieur renvoient un `422` avec le code `too-many-ids`. Pour obtenir les décomptes de plus de pages, répartissez-les sur plusieurs appels.

L'endpoint en masse est la meilleure façon d'afficher les décomptes pour une liste de pages, comme un index d'articles ou une page de catégorie. Un seul appel couvre toute la liste, depuis le navigateur ou depuis votre serveur. Aucune clé d'API n'est nécessaire.

### Crédits

Chaque appel aux endpoints publics de décompte utilise un Small Widget Credit, et aucun crédit d'API. Un appel en masse utilise un crédit quel que soit le nombre de `urlIds` qu'il contient, donc récupérer les décomptes d'une liste de 50 articles en un seul appel en masse coûte 1 crédit au lieu de 50.

### Comportement des endpoints publics / Mise en cache

Les endpoints publics disposent d'un mécanisme de mise en cache de 60 secondes pour gérer les pics de trafic. En interne, il s'agit d'un cache LRU en mémoire par thread sur le serveur,
vous pouvez donc voir les décomptes changer légèrement (augmenter puis redescendre temporairement) lorsque les gens laissent beaucoup de commentaires.

Les endpoints publics renvoient toujours le décompte *total* de commentaires, et non le décompte de commentaires racine.

### API / SDK côté serveur

Pour obtenir les commentaires depuis votre serveur, il faut appeler l'[API Pages](/guide-api.html#page-structure) et récupérer l'objet page, qui contient le décompte total de commentaires
et le décompte de commentaires racine. Nous fournissons des SDK qui vous permettent d'appeler cette API sans construire la requête API manuellement, et qui fournissent des valeurs de retour typées.

`GET /api/v1/pages/by-url-id` renvoie une seule page. `GET /api/v1/pages` renvoie toutes les pages de votre compte en une seule réponse, sans pagination, donc sur un site avec
de nombreuses pages, il est destiné à une synchronisation complète occasionnelle, et non à l'affichage de décomptes. Pour afficher les décomptes de plusieurs pages à la fois, utilisez l'endpoint de décompte en masse ci-dessus.