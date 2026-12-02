Umjesto renderiranja widgeta na svakoj priči rute, frontend ga može renderirati iz bloka. Urednici dodaju blok pričama koje trebaju imati komentare, na poziciju gdje komentari trebaju appearati. Ovo zamjenjuje `FastComments` komponentu na stranici iz [Add the Widget in Next.js](#storyblok-nextjs).

#### Stvaranje bloka u Storybloku

1. U svom Storyblok prostoru otvorite Block Library i odaberite + New Block.
2. Odaberite tip bloka Nestable.
3. Unesite `fastcomments` kao tehnički naziv. Bloku nisu potrebna polja.

Urednici zatim mogu dodati blok u polje blokova priče, poput polja `body` tipa sadržaja `page`, u Visual Editoru. U API odgovoru blok se pojavljuje u polju s `component: 'fastcomments'`.

#### Renderiranje bloka u frontendu

Komponenta bloka prima podatke bloka, koji ne uključuju UUID priče. `StoryblokBlock` prosljeđuje sve propove osim `block` registriranoj komponenti, pa stranica prosljeđuje UUID priče dolje kao `storyUuid` prop.

Stvorite komponentu za blok:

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače zamijenite `demo` svojim tenant ID-om.

Registrirajte ga u `src/lib/storyblok.js`. Ključ mora odgovarati tehničkom nazivu bloka:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regija vašeg Storyblok prostora: eu, us, ap, ca ili cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Prosljedite `storyUuid` iz `page` komponente blokovima u njenom polju `body`:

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

U ruti prosljedite UUID priče najvišoj `StoryblokBlock` komponenti te uklonite `FastComments` komponentu i njen import:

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

`page` komponenta u Storyblokovom Next.js vodiču već renderira `<main>` element, pa ruta vraća `StoryblokBlock` bez omotača.

Ako je FastComments blok smješten unutar drugog bloka, poput grida, komponenta tog bloka također mora prosljeđivati `storyUuid` svojim ugniježđenim `StoryblokBlock` elementima. Inače FastComments blok ne prima UUID i ne renderira ništa.