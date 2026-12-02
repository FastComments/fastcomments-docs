Dans Strapi 5, un document regroupe les versions brouillon et publiée d'une entrée pour chaque locale, et l'API REST identifie un document par son `documentId`. Utiliser le `documentId` comme ID de thread FastComments permet de garder les commentaires attachés à l'entrée lorsque son slug, son titre ou son URL changent.

Le frontend charge généralement une entrée par son slug. Les exemples de ce guide utilisent un type de collection avec l'ID d'API pluriel `articles` et un champ `slug`. Remplacez-les par les noms de votre propre type de contenu et champ.

[inline-code-attrs-start title = 'Trouver une entrée par slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

La réponse contient les entrées correspondantes dans le tableau `data`. Chaque entrée inclut son `documentId` :

[inline-code-attrs-start title = 'Réponse'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Utilisez `data[0].documentId` comme ID de thread. N'utilisez pas le `id` numérique : dans Strapi 5, il diffère entre les locales d'un même document.

#### Accès à l'API REST

Les types de contenu sont privés par défaut. Pour permettre au frontend de lire les entrées, faites l'une des choses suivantes :

- Dans le panneau d'administration, ouvrez le plugin Users & Permissions > Roles, modifiez le rôle Public, activez l'action `find` pour le type de contenu, puis cliquez sur Save.
- Créez un token en lecture seule dans Settings > Global settings > API Tokens et envoyez-le dans l'en-tête `Authorization: Bearer <token>`. Envoyez le token uniquement depuis du code côté serveur afin qu'il ne soit pas exposé aux navigateurs.

#### Contenu publié et locales

L'API REST renvoie la version publiée des documents, sauf si la requête définit `status=draft`. Le `documentId` est le même pour la version brouillon et la version publiée.

Toutes les locales d'un document partagent un même `documentId`, donc chaque locale d'une entrée affiche le même thread de commentaires. Pour conserver un thread séparé par locale, combinez les deux valeurs, par exemple `documentId + '-' + locale`.

#### Strapi 4

Dans Strapi 4, la réponse de l'API REST n'inclut pas de `documentId`. Chaque entrée possède un `id` numérique et ses champs sont imbriqués sous `attributes`. Utilisez `data[0].id` comme ID de thread et lisez les champs depuis `data[0].attributes`.