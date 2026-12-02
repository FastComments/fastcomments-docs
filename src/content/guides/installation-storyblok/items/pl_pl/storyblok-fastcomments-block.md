Zamiast renderować widżet w każdej historii trasy, frontend może renderować go z bloku. Redaktorzy dodają blok do historii, które mają zawierać komentarze, w miejscu, gdzie komentarze mają się pojawiać. To zastępuje komponent `FastComments` na stronie z [Add the Widget in Next.js](#storyblok-nextjs).

#### Tworzenie bloku w Storyblok

1. W swojej przestrzeni Storyblok otwórz Block Library i wybierz + New Block.
2. Wybierz typ bloku Nestable.
3. Wpisz `fastcomments` jako nazwę techniczną. Blok nie wymaga żadnych pól.

Redaktorzy mogą następnie dodać blok do pola bloków historii, takiego jak pole `body` typu zawartości `page`, w Visual Editor. W odpowiedzi API blok pojawia się w polu z `component: 'fastcomments'`.

#### Renderowanie bloku we frontendzie

Komponent bloku otrzymuje dane bloku, które nie zawierają UUID historii. `StoryblokBlock` przekazuje wszystkie propsy inne niż `block` do zarejestrowanego komponentu, więc strona przekazuje UUID historii w dół jako prop `storyUuid`.

Utwórz komponent dla bloku:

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment kodu zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Zarejestruj go w `src/lib/storyblok.js`. Klucz musi odpowiadać nazwie technicznej bloku:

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

Przekaż `storyUuid` z komponentu `page` do bloków w polu `body`:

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

W trasie przekaż UUID historii do najwyższego poziomu `StoryblokBlock` i usuń komponent `FastComments` oraz jego import:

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

Komponent `page` w przewodniku Storyblok dla Next.js już renderuje element `<main>`, więc trasa zwraca `StoryblokBlock` bez wrappera.

Jeśli blok FastComments jest umieszczony wewnątrz innego bloku, takiego jak siatka, komponent tego bloku również musi przekazywać `storyUuid` do swoich zagnieżdżonych elementów `StoryblokBlock`. W przeciwnym razie blok FastComments nie otrzyma UUID i niczego nie wyrenderuje.