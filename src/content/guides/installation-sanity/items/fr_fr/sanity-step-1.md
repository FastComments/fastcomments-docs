Chaque document Sanity possède un `_id`, et cet identifiant ne peut pas être modifié après la création du document. Utiliser le `_id` comme identifiant de thread FastComments permet de garder les commentaires attachés au document lorsque son slug, son titre ou son URL changent.

Le frontend charge généralement un document par son slug. Les exemples de ce guide utilisent un type de document nommé `post` avec un champ `slug`. Remplacez-les par les noms de votre propre type de document et champ.

Créez un client avec `@sanity/client`, par exemple dans `sanity/client.ts`. Remplacez l'ID de projet et le dataset par les valeurs de votre projet Sanity :

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Interrogez le document par slug et sélectionnez son `_id` avec GROQ :

[inline-code-attrs-start title = 'Récupérer un Post par Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id est l'identifiant du thread, par exemple "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Brouillons et `_id` publié

Sanity stocke un brouillon non publié comme un document séparé dont l'ID est l'ID publié avec le préfixe `drafts.`, par exemple `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. Le `_id` du document publié n'a pas de préfixe. Le frontend doit utiliser le `_id` publié afin que le brouillon et la page publiée affichent le même thread.

- Avec la version d'API `2025-02-19` et ultérieure, les requêtes utilisent la perspective `published` par défaut et ne renvoient que les documents publiés, donc `_id` n'a pas de préfixe.
- Avec la perspective `drafts`, utilisée pour les aperçus, `_id` est l'ID publié et l'ID du brouillon se trouve dans `_originalId`.
- Avec la perspective `raw`, qui est la valeur par défaut pour les versions d'API antérieures à `2025-02-19`, une requête authentifiée peut renvoyer des brouillons en plus des documents publiés. Définissez `perspective: 'published'` dans `createClient`, ou supprimez le préfixe `drafts.` de `_id` avant de le passer à FastComments.