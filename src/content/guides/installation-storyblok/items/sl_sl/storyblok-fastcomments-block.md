Namesto upodabljanja pripomočka na vsaki zgodbi poti ga lahko frontend upodobi iz bloka. Uredniki dodajo blok zgodbam, ki naj imajo komentarje, na mesto, kjer naj se komentarji pojavijo. To nadomesti komponento `FastComments` na strani iz [Dodajanje pripomočka v Next.js](#storyblok-nextjs).

#### Ustvarjanje bloka v Storyblok

1. V svojem Storyblok prostoru odprite Block Library in izberite + New Block.
2. Izberite vrsto bloka Nestable.
3. Vnesite `fastcomments` kot tehnično ime. Blok ne potrebuje nobenih polj.

Uredniki lahko nato blok dodajo v polje blocks zgodbe, na primer v polje `body` vrste vsebine `page`, v Visual Editorju. V odgovoru API se blok prikaže v polju z `component: 'fastcomments'`.

#### Upodabljanje bloka v frontendu

Komponenta bloka prejme podatke bloka, ki ne vključujejo UUID zgodbe. `StoryblokBlock` vse rekvizite razen `block` posreduje registrirani komponenti, zato stran posreduje UUID zgodbe navzdol kot rekvizit `storyUuid`.

Ustvarite komponento za blok:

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

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš ID najemnika. Sicer zamenjajte `demo` z vašim ID-jem najemnika.

Registrirajte ga v `src/lib/storyblok.js`. Ključ se mora ujemati s tehničnim imenom bloka:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regija vašega Storyblok prostora: eu, us, ap, ca ali cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Posredujte `storyUuid` iz komponente `page` blokom v njenem polju `body`:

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

V poti posredujte UUID zgodbe najvišji komponenti `StoryblokBlock` in odstranite komponento `FastComments` ter njen uvoz:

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

Komponenta `page` v Storyblokovem vodniku za Next.js že upodablja element `<main>`, zato pot vrne `StoryblokBlock` brez ovoja.

Če je blok FastComments postavljen znotraj drugega bloka, na primer mreže, mora komponenta tega bloka prav tako posredovati `storyUuid` svojim ugnezdjenim elementom `StoryblokBlock`. Sicer blok FastComments ne prejme UUID in ne upodabi ničesar.