Cette étape utilise le Next.js App Router et la [bibliothèque FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, qui prend en charge Next.js 13 à 16 avec React 18 ou 19. Installez la bibliothèque et le client Sanity dans le projet Next.js :

[inline-code-attrs-start title = 'Installation des paquets'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Afficher le widget sur la page de l'article

La page est un Server Component. Elle interroge l'article depuis Sanity par slug et transmet le `_id` de l'article au widget de commentaires comme `urlId`. Créez `app/posts/[slug]/page.tsx`, en utilisant le client de l'étape 1 :

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

L'exemple importe le client depuis `sanity/client.ts` à la racine du projet. Ajustez le chemin d'importation selon l'emplacement de votre fichier client. Remplacez `https://example.com/posts/` par l'URL publique de vos pages d'articles.

- `urlId` identifie le fil de commentaires. Il est défini sur le `_id` de l'article.
- `url` est le lien vers la page que FastComments utilise dans les notifications.
- `key` fait monter un nouveau widget par React lorsque le lecteur passe d'un article à un autre.
- Le composant `FastComments` déclare lui-même `'use client'`, il peut donc être rendu depuis un Server Component sans wrapper.

Dans Next.js 14 et antérieur, `params` est un objet simple au lieu d'une Promise, et `await` dessus renvoie le même objet.

#### Comptes UE

Si votre compte FastComments est dans la région UE, ajoutez `region="eu"` au composant `FastComments`.