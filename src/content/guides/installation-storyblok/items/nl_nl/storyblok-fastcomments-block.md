In plaats van de widget op elke story van een route te renderen, kan de frontend deze renderen vanuit een block. Redacteuren voegen het block toe aan de stories die reacties moeten hebben, op de positie waar de reacties moeten verschijnen. Dit vervangt de `FastComments` component in de pagina uit [Add the Widget in Next.js](#storyblok-nextjs).

#### Maak het Block aan in Storyblok

1. Open in je Storyblok space de Block Library en selecteer + New Block.
2. Kies het blocktype Nestable.
3. Voer `fastcomments` in als technische naam. Het block heeft geen velden nodig.

Redacteuren kunnen het block vervolgens via de Visual Editor toevoegen aan het blocks-veld van een story, zoals het `body`-veld van het `page` content type. In de API-respons verschijnt het block in het veld met `component: 'fastcomments'`.

#### Render het Block in de Frontend

Een block-component ontvangt de blockdata, die de story UUID niet bevat. `StoryblokBlock` geeft alle props anders dan `block` door aan de geregistreerde component, dus de pagina geeft de story UUID door als `storyUuid` prop.

Maak de component voor het block aan:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Registreer het in `src/lib/storyblok.js`. De key moet overeenkomen met de technische naam van het block:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // De regio van je Storyblok space: eu, us, ap, ca, of cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Geef `storyUuid` door van de `page` component naar de blocks in het `body`-veld:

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

Geef in de route de story UUID door aan de `StoryblokBlock` op het hoogste niveau, en verwijder de `FastComments` component en de bijbehorende import:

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

De `page` component in Storyblok's Next.js guide rendert al een `<main>` element, dus de route geeft `StoryblokBlock` terug zonder wrapper.

Als het FastComments block binnen een ander block wordt geplaatst, zoals een grid, moet de component van dat block ook `storyUuid` doorgeven aan zijn geneste `StoryblokBlock` elementen. Anders ontvangt het FastComments block geen UUID en rendert het niets.