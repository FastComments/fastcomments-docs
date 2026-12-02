Un champ Booléen sur le type de contenu permet aux éditeurs de désactiver les commentaires pour des entrées individuelles. Le frontend lit le champ et affiche le widget uniquement lorsque les commentaires sont activés.

#### Ajouter le champ dans le Content-Type Builder

Le Content-Type Builder est disponible uniquement lorsque Strapi s'exécute en mode développement.

1. Ouvrez le Content-Type Builder et sélectionnez le type de collection, par exemple Article.
2. Cliquez sur Add another field et choisissez Boolean.
3. Saisissez `commentsEnabled` comme nom. Dans les paramètres avancés, définissez la valeur par défaut sur `true`.
4. Cliquez sur Finish, puis sur Save.

Le Content-Type Builder écrit le champ dans le fichier `schema.json` du type de contenu, par exemple `src/api/article/content-types/article/schema.json`. L'attribut peut également être ajouté directement dans ce fichier :

[inline-code-attrs-start title = 'Attribut schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Vérifier le champ dans le frontend

L'API REST renvoie le champ avec les autres champs de l'entrée. Dans la page Next.js de l'étape 2, affichez le composant `FastComments` uniquement lorsque le champ n'est pas `false` :

[inline-code-attrs-start title = 'Rendu conditionnel'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

La vérification utilise `!== false` afin que les entrées sans valeur pour ce champ, telles que les entrées créées avant l'ajout du champ, affichent toujours les commentaires.

Masquer le widget ne supprime pas les commentaires existants de l'entrée. Ils sont affichés à nouveau lorsque le champ est remis sur `true`.