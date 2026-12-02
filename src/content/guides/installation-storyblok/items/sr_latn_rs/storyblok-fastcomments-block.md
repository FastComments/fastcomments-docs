Umesto da se vidžet renderuje na svakoj priči rute, frontend ga može renderovati iz bloka. Urednici dodaju blok pričama koje treba da imaju komentare, na poziciju gde komentari treba da se pojave. Ovo zamenjuje komponentu `FastComments` na stranici iz [Add the Widget in Next.js](#storyblok-nextjs).

#### Kreirajte blok u Storyblok-u

1. U svom Storyblok prostoru otvorite Block Library i izaberite + New Block.
2. Izaberite tip bloka Nestable.
3. Unesite `fastcomments` kao tehnički naziv. Bloku nisu potrebna polja.

Urednici zatim mogu dodati blok u polje blokova priče, na primer u polje `body` tipa sadržaja `page`, u Visual Editor-u. U API odgovoru blok se pojavljuje u polju sa `component: 'fastcomments'`.

#### Renderujte blok u frontendu

Komponenta bloka prima podatke bloka, koji ne uključuju UUID priče. `StoryblokBlock` prosleđuje sve propove osim `block` registrovanoj komponenti, pa stranica prosleđuje UUID priče naniže kao `storyUuid` prop.

Kreirajte komponentu za blok:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-jem.

Registrujte ga u `src/lib/storyblok.js`. Ključ mora odgovarati tehničkom nazivu bloka:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Region vašeg Storyblok prostora: eu, us, ap, ca ili cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Prosledite `storyUuid` iz komponente `page` blokovima u njenom polju `body`:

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

U ruti prosledite UUID priče najvišem nivou `StoryblokBlock`, i uklonite komponentu `FastComments` i njen import:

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

Komponenta `page` u Storyblok-ovom Next.js vodiču već renderuje `<main>` element, pa ruta vraća `StoryblokBlock` bez omotača.

Ako je FastComments blok smešten unutar drugog bloka, na primer grida, komponenta tog bloka takođe mora proslediti `storyUuid` svojim ugnježdenim `StoryblokBlock` elementima. U suprotnom FastComments blok ne prima UUID i ne renderuje ništa.