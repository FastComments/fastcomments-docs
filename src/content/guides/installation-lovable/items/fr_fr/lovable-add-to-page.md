La page qui affiche l'enregistrement doit importer le composant et lui passer les valeurs de l'enregistrement. Dans cet exemple, la page a chargé un article de blog dans une variable nommée `post` :

[inline-code-attrs-start title = 'Commentaires sur une page d\'article de blog'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Le nom de la variable, les noms des champs et le chemin dépendent de votre projet. Si le projet ne définit pas l'alias d'importation `@`, utilisez un chemin relatif vers le composant.

#### Valeurs

- `urlId` identifie le fil de commentaires. Utilisez une valeur qui ne change pas, comme l'identifiant en base de données de l'enregistrement. Si le slug est utilisé à la place, modifier le slug démarre un nouveau fil. Voir [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` est utilisée dans les e-mails de notification et les liens de modération. Utilisez l'adresse de l'application publiée, afin que les liens dans les e-mails ne pointent pas vers l'aperçu Lovable.
- `pageTitle` est stockée avec le fil pour être utilisée dans les outils de modération.

Sur une page qui n'affiche pas d'enregistrement, utilisez une valeur fixe pour `urlId`, par exemple `urlId="about"`. Chaque page qui doit avoir son propre fil a besoin d'une valeur différente.

Lorsqu'un visiteur passe d'un article à un autre sans rechargement complet de la page, la prop `urlId` change et le widget charge le fil du nouvel article. Cela nécessite `fastcomments-react` 4.1.4 ou une version ultérieure. Pour mettre à jour une version antérieure, demandez à Lovable dans le chat du projet de mettre à jour `fastcomments-react` vers la dernière version.

L'aperçu et l'application publiée utilisent les mêmes valeurs `urlId`, donc les commentaires publiés dans l'aperçu apparaissent également dans l'application publiée.