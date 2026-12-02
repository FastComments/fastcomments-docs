Invece di renderizzare il widget su ogni storia di una route, il frontend può renderizzarlo da un blocco. Gli editor aggiungono il blocco alle storie che devono avere i commenti, nella posizione in cui i commenti devono apparire. Questo sostituisce il componente `FastComments` nella pagina di [Add the Widget in Next.js](#storyblok-nextjs).

#### Creare il Blocco in Storyblok

1. Nel tuo spazio Storyblok, apri la Block Library e seleziona + New Block.
2. Scegli il tipo di blocco Nestable.
3. Inserisci `fastcomments` come nome tecnico. Il blocco non necessita di campi.

Gli editor possono quindi aggiungere il blocco al campo blocks di una storia, come il campo `body` del content type `page`, nell'Editor Visivo. Nella risposta API, il blocco appare nel campo con `component: 'fastcomments'`.

#### Renderizzare il Blocco nel Frontend

Un componente di blocco riceve i dati del blocco, che non includono l'UUID della storia. `StoryblokBlock` passa qualsiasi prop diverso da `block` al componente registrato, quindi la pagina passa l'UUID della storia verso il basso come prop `storyUuid`.

Crea il componente per il blocco:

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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. Altrimenti, sostituisci `demo` con il tuo tenant ID.

Registralo in `src/lib/storyblok.js`. La chiave deve corrispondere al nome tecnico del blocco:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La regione del tuo spazio Storyblok: eu, us, ap, ca, o cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Passa `storyUuid` dal componente `page` ai blocchi nel suo campo `body`:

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

Nella route, passa l'UUID della storia al `StoryblokBlock` di primo livello e rimuovi il componente `FastComments` e il suo import:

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

Il componente `page` nella guida Next.js di Storyblok renderizza già un elemento `<main>`, quindi la route restituisce `StoryblokBlock` senza un wrapper.

Se il blocco FastComments è posizionato all'interno di un altro blocco, come una griglia, il componente di quel blocco deve anch'esso passare `storyUuid` ai suoi elementi `StoryblokBlock` annidati. Altrimenti il blocco FastComments non riceve alcun UUID e non renderizza nulla.