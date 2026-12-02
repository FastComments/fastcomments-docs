Statt das Widget bei jedem Story-Abschnitt einer Route zu rendern, kann das Frontend es aus einem Block rendern. Redakteure fügen den Block zu den Stories hinzu, die Kommentare enthalten sollen, an der Position, an der die Kommentare erscheinen sollen. Dies ersetzt die `FastComments`-Komponente auf der Seite aus [Add the Widget in Next.js](#storyblok-nextjs).

#### Block in Storyblok erstellen

1. Öffnen Sie in Ihrem Storyblok-Space die Block Library und wählen Sie + New Block.
2. Wählen Sie den Nestable-Blocktyp.
3. Geben Sie `fastcomments` als technischen Namen ein. Der Block benötigt keine Felder.

Redakteure können den Block dann über den Visual Editor zum Blocks-Feld einer Story hinzufügen, z. B. zum `body`-Feld des `page`-Content-Typs. In der API-Antwort erscheint der Block im Feld mit `component: 'fastcomments'`.

#### Block im Frontend rendern

Eine Block-Komponente erhält die Blockdaten, die die Story-UUID nicht enthalten. `StoryblokBlock` reicht alle Props außer `block` an die registrierte Komponente weiter, sodass die Seite die Story-UUID als `storyUuid`-Prop weitergibt.

Erstellen Sie die Komponente für den Block:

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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Registrieren Sie sie in `src/lib/storyblok.js`. Der Schlüssel muss dem technischen Namen des Blocks entsprechen:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // The region of your Storyblok space: eu, us, ap, ca, or cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Übergeben Sie `storyUuid` von der `page`-Komponente an die Blöcke in ihrem `body`-Feld:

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

Übergeben Sie in der Route die Story-UUID an den obersten `StoryblokBlock` und entfernen Sie die `FastComments`-Komponente samt deren Import:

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

Die `page`-Komponente in Storybloks Next.js-Anleitung rendert bereits ein `<main>`-Element, daher gibt die Route `StoryblokBlock` ohne Wrapper zurück.

Wenn der FastComments-Block innerhalb eines anderen Blocks platziert wird, z. B. eines Grids, muss die Komponente dieses Blocks `storyUuid` ebenfalls an ihre verschachtelten `StoryblokBlock`-Elemente weitergeben. Andernfalls erhält der FastComments-Block keine UUID und rendert nichts.