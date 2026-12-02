Cet exemple utilise le Next.js App Router et la [bibliothèque FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, qui prend en charge Next.js 13 à 16 avec React 18 ou 19.

[inline-code-attrs-start title = 'Installer la bibliothèque FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La page ci-dessous est un composant serveur pour la route `/blog/[slug]`. Elle récupère l'entrée avec la fonction `getPostBySlug` de l'étape précédente et affiche le widget de commentaires avec l'ID de l'entrée comme `urlId` :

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

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Remarques sur l'exemple :

- Le composant `FastComments` déclare lui-même `'use client'`, il peut donc être rendu depuis un composant serveur sans wrapper.
- Le client Contentful ne s'exécute que côté serveur dans cette page, de sorte que le jeton d'accès n'est pas envoyé au navigateur et que les variables d'environnement n'ont pas besoin du préfixe `NEXT_PUBLIC_`.
- La prop `key` fait monter un nouveau widget par React lorsque le lecteur passe d'une entrée à une autre.
- `params` est une promesse dans Next.js 15 et versions ultérieures. Dans Next.js 13 et 14, il s'agit d'un objet simple, et `await` sur celui-ci renvoie le même objet.
- Pour les comptes de la région UE, ajoutez `region="eu"` au composant.

Le widget de commentaires utilise l'URL de la page actuelle comme lien pour les e-mails de notification et la page de modération. Pour lier les commentaires à une URL différente, passez une prop `url`. Voir [Comment les commentaires sont liés aux pages et aux articles](/guide-customizations-and-configuration.html#url-id).

Pour les applications React qui n'utilisent pas Next.js, la [bibliothèque React](/guide-lib-react.html) fournit le composant `FastCommentsCommentWidget`, qui prend les mêmes props `tenantId` et `urlId`.