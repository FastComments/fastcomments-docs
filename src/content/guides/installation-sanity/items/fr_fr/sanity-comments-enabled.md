Un champ booléen sur le type de document permet aux éditeurs de désactiver les commentaires pour des documents individuels. Le frontend lit le champ et affiche le widget uniquement lorsque les commentaires sont activés.

#### Ajouter le champ au schéma

Ajoutez un champ `commentsEnabled` au schéma du type de document dans votre projet Studio :

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // champs existants tels que title et slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` définit le champ à `true` pour les documents créés dans Studio après l'ajout du champ. Les documents existants ne contiennent pas la clé `commentsEnabled` tant qu'un éditeur n'a pas défini le champ, et GROQ renvoie `null` pour la clé manquante.

#### Vérifier le champ dans le frontend

Ajoutez le champ à la projection GROQ :

[inline-code-attrs-start title = 'Requête GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Dans la page Next.js de l'étape 2, affichez le composant `FastComments` uniquement lorsque le champ n'est pas `false` :

[inline-code-attrs-start title = 'Rendu conditionnel'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

La vérification utilise `!== false` afin que les documents sans valeur pour ce champ affichent toujours les commentaires. Pour masquer les commentaires sur les documents sans valeur à la place, utilisez `post.commentsEnabled === true`.

Masquer le widget ne supprime pas les commentaires existants du document. Ils sont affichés à nouveau lorsque le champ est remis à `true`.