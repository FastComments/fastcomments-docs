Cette étape utilise le Next.js App Router et la [bibliothèque FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, qui prend en charge Next.js 13 à 16 avec React 18 ou 19. Installez la bibliothèque dans le projet Next.js :

[inline-code-attrs-start title = 'Installer la bibliothèque FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Afficher le widget sur la page d'un article

La page est un Server Component. Elle récupère l'article depuis Strapi par slug et transmet le `documentId` de l'article au widget de commentaires en tant que `urlId`. Créez `app/articles/[slug]/page.tsx` :

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Définissez `STRAPI_URL` et `STRAPI_API_TOKEN` dans l'environnement de l'application Next.js, par exemple dans `.env.local`. Si le rôle Public dispose de la permission `find`, supprimez l'option `headers`. Remplacez `https://example.com/articles/` par l'URL publique de vos pages d'articles.

- `urlId` identifie le fil de commentaires. Il est défini sur le `documentId` de l'article.
- `url` est le lien vers la page que FastComments utilise dans les notifications.
- `key` fait en sorte que React monte un nouveau widget lorsque le lecteur passe d'un article à un autre.
- Le composant `FastComments` déclare lui-même `'use client'`, il peut donc être rendu depuis un Server Component sans wrapper.

Dans Next.js 14 et versions antérieures, `params` est un objet simple au lieu d'une Promise, et `await` dessus renvoie le même objet.

#### Comptes UE

Si votre compte FastComments se trouve dans la région UE, ajoutez `region="eu"` au composant `FastComments`.