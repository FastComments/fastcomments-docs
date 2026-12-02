Au lieu de rendre le widget sur chaque story d'une route, le frontend peut le rendre à partir d'un bloc. Les éditeurs ajoutent le bloc aux stories qui doivent contenir des commentaires, à la position où les commentaires doivent apparaître. Cela remplace le composant `FastComments` dans la page de [Add the Widget in Next.js](#storyblok-nextjs).

#### Créer le bloc dans Storyblok

1. Dans votre espace Storyblok, ouvrez la Block Library et sélectionnez + New Block.
2. Choisissez le type de bloc Nestable.
3. Saisissez `fastcomments` comme nom technique. Le bloc n'a besoin d'aucun champ.

Les éditeurs peuvent ensuite ajouter le bloc au champ de blocs d'une story, comme le champ `body` du type de contenu `page`, dans l'éditeur visuel. Dans la réponse de l'API, le bloc apparaît dans le champ avec `component: 'fastcomments'`.

#### Rendre le bloc dans le frontend

Un composant de bloc reçoit les données du bloc, qui n'incluent pas l'UUID de la story. `StoryblokBlock` transmet toutes les props autres que `block` au composant enregistré, la page transmet donc l'UUID de la story vers le bas via une prop `storyUuid`.

Créez le composant pour le bloc :

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Enregistrez-le dans `src/lib/storyblok.js`. La clé doit correspondre au nom technique du bloc :

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La région de votre espace Storyblok : eu, us, ap, ca ou cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Transmettez `storyUuid` du composant `page` aux blocs de son champ `body` :

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

Dans la route, transmettez l'UUID de la story au `StoryblokBlock` de premier niveau, et supprimez le composant `FastComments` et son import :

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

Le composant `page` du guide Next.js de Storyblok rend déjà un élément `<main>`, la route retourne donc `StoryblokBlock` sans wrapper.

Si le bloc FastComments est placé à l'intérieur d'un autre bloc, comme une grille, le composant de ce bloc doit également transmettre `storyUuid` à ses éléments `StoryblokBlock` imbriqués. Sinon, le bloc FastComments ne reçoit aucun UUID et ne rend rien.