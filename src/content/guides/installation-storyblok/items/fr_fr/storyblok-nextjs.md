Cet exemple utilise le Next.js App Router et la [bibliothèque FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, qui prend en charge Next.js 13 à 16 avec React 18 ou 19.

[inline-code-attrs-start title = 'Installer la bibliothèque FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La page ci-dessous est un composant serveur pour la route `/blog/[slug]`. Elle suppose que les articles de blog sont des stories dans un dossier avec le slug `blog`, donc le slug complet d'un article est `blog/<slug>`. Elle affiche le contenu de la story avec `StoryblokBlock` puis le widget de commentaires, avec l'UUID de la story comme `urlId` :

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Remarques sur l'exemple :

- Le composant `FastComments` déclare lui-même `'use client'`, il peut donc être rendu depuis un composant serveur sans wrapper.
- Le client API Storyblok ne s'exécute que sur le serveur dans cette page, ainsi le token d'accès n'est pas envoyé au navigateur et `STORYBLOK_DELIVERY_API_TOKEN` n'a pas besoin du préfixe `NEXT_PUBLIC_`.
- La prop `key` fait monter un nouveau widget à React lorsque le lecteur passe d'une story à une autre.
- `params` est une promesse dans Next.js 15 et versions ultérieures. Dans Next.js 13 et 14, c'est un objet simple, et `await` dessus renvoie le même objet.
- Pour les comptes de la région UE, ajoutez `region="eu"` au composant `FastComments`. Ce paramètre est indépendant de la région de l'espace Storyblok.

Le widget de commentaires utilise l'URL de la page actuelle comme lien pour les e-mails de notification et la page de modération. Pour lier les commentaires à une URL différente, passez une prop `url`. Voir [Comment les commentaires sont liés aux pages et articles](/guide-customizations-and-configuration.html#url-id).

Pour les applications React qui n'utilisent pas Next.js, la [bibliothèque React](/guide-lib-react.html) fournit le composant `FastCommentsCommentWidget`, qui prend les mêmes props `tenantId` et `urlId`.

Pour permettre aux éditeurs de choisir quelles stories ont des commentaires et où le widget apparaît dans la story, rendez plutôt le widget depuis un bloc, comme décrit dans [Ajouter un bloc FastComments pour les éditeurs](#storyblok-fastcomments-block).