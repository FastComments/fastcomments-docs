I stedet for at rendere widgetten på hver story i en route kan frontend'en rendere den fra en block. Redaktører tilføjer blocken til de stories, der skal have kommentarer, på det sted, hvor kommentarerne skal vises. Dette erstatter `FastComments`-komponenten på siden fra [Add the Widget in Next.js](#storyblok-nextjs).

#### Opret blocken i Storyblok

1. I dit Storyblok space skal du åbne Block Library og vælge + New Block.
2. Vælg block-typen Nestable.
3. Indtast `fastcomments` som det tekniske navn. Blocken behøver ingen felter.

Redaktører kan derefter tilføje blocken til en story's blocks-felt, f.eks. `body`-feltet på `page`-content-typen, i Visual Editor. I API-svaret vises blocken i feltet med `component: 'fastcomments'`.

#### Render blocken i frontend'en

En block-komponent modtager block-dataene, som ikke inkluderer story'ens UUID. `StoryblokBlock` videresender alle props undtagen `block` til den registrerede komponent, så siden videresender story'ens UUID som en `storyUuid`-prop.

Opret komponenten til blocken:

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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant ID. Ellers skal du erstatte `demo` med dit tenant ID.

Registrér den i `src/lib/storyblok.js`. Nøglen skal svare til blockens tekniske navn:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regionen for dit Storyblok space: eu, us, ap, ca eller cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Videresend `storyUuid` fra `page`-komponenten til blockene i dens `body`-felt:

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

I routen skal du videresende story'ens UUID til den øverste `StoryblokBlock` og fjerne `FastComments`-komponenten og dens import:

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

`page`-komponenten i Storyblok's Next.js-guide renderer allerede et `<main>`-element, så routen returnerer `StoryblokBlock` uden en wrapper.

Hvis FastComments-blocken er placeret inde i en anden block, f.eks. et grid, skal den block's komponent også videresende `storyUuid` til sine indlejrede `StoryblokBlock`-elementer. Ellers modtager FastComments-blocken ingen UUID og renderer ingenting.