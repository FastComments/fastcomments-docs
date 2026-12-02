Pour permettre aux éditeurs d'activer ou de désactiver les commentaires pour des entrées individuelles, ajoutez un champ Booléen au type de contenu et vérifiez-le dans le frontend avant de rendre le widget.

#### Ajouter le champ au modèle de contenu

1. Dans l'application web Contentful, allez dans l'onglet Content model et ouvrez le type de contenu, par exemple Blog Post.
2. Cliquez sur Add field et sélectionnez Boolean.
3. Saisissez `Comments Enabled` comme nom et vérifiez que l'ID du champ est `commentsEnabled`.
4. Cliquez sur Add and configure. Vous pouvez éventuellement définir une valeur par défaut dans l'onglet Default value. Contentful applique les valeurs par défaut aux entrées lors de leur création.
5. Cliquez sur Confirm, puis sur Save pour enregistrer le type de contenu.

#### Vérifier le champ dans le frontend

La version suivante de la page Next.js affiche le widget sauf si le champ `commentsEnabled` de l'entrée est `false`. Les entrées créées avant l'existence du champ, et qui n'ont pas de valeur pour celui-ci, affichent les commentaires.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Pour afficher les commentaires uniquement sur les entrées où un éditeur a défini le champ à `true`, utilisez `post.fields.commentsEnabled === true` à la place.

Masquer le widget ne supprime pas les commentaires de l'entrée. Lorsque le champ est modifié à nouveau, le fil existant est réaffiché car il est toujours stocké sous l'ID de l'entrée.

Pour permettre la lecture des commentaires existants tout en empêchant les nouveaux, conservez le widget et passez `readonly={true}` au composant au lieu de le masquer. Voir [Empêcher les nouvelles réponses et désactiver les votes](/guide-customizations-and-configuration.html#readonly).