Chaque entrée Contentful possède un identifiant unique dans sa propriété `sys.id`. Les propriétés `sys` de Contentful ne peuvent pas être modifiées, donc l'identifiant reste le même lorsqu'un éditeur change le slug, le titre ou tout autre champ de l'entrée. Passer `sys.id` à FastComments comme `urlId` permet de garder le fil de commentaires de l'entrée attaché à celle-ci lorsque son slug ou la structure d'URL du site changent.

Les exemples de ce guide utilisent la bibliothèque JavaScript de Contentful, `contentful`, qui fonctionne dans Node.js et dans le navigateur :

[inline-code-attrs-start title = 'Installer la bibliothèque Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Le module suivant crée un client pour la Content Delivery API et recherche une entrée d'article de blog par son slug. Il suppose l'existence d'un type de contenu avec l'identifiant `blogPost` qui possède un champ `slug`. L'identifiant de l'espace et le jeton d'accès de la Content Delivery API sont lus à partir de variables d'environnement.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` renvoie une collection dont le tableau `items` contient les entrées correspondantes. Chaque entrée possède un objet `sys`, qui contient l'identifiant, et un objet `fields` avec les valeurs des champs du type de contenu. Pour l'entrée renvoyée ci-dessus, l'identifiant du fil de commentaires est `entry.sys.id`, par exemple `5PeGS2SoZGSa4GuiQsigQu`.

Exigences de la Content Delivery API qui s'appliquent à cette requête :

- `content_type` est requis chaque fois que la requête filtre sur `fields`.
- Le filtre d'égalité `'fields.slug': slug` ne fonctionne pas sur les champs de texte long (type d'API `Text`). Le champ slug doit être un champ de texte court (type d'API `Symbol`).