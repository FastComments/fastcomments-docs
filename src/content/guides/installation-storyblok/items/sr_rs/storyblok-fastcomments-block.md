Уместо да се виџет приказује на свакој причи руте, фронтенд може да га приказује из блока. Уредници додају блок причама које треба да имају коментаре, на позицију где коментари треба да се појаве. Ово замењује компоненту `FastComments` на страници из [Додајте виџет у Next.js](#storyblok-nextjs).

#### Направите блок у Storyblok-у

1. У свом Storyblok простору отворите Block Library и изаберите + New Block.
2. Изаберите тип блока Nestable.
3. Унесите `fastcomments` као технички назив. Блоку нису потребна поља.

Уредници затим могу да додају блок у поље blocks неке приче, као што је поље `body` типа садржаја `page`, у Visual Editor-у. У API одговору блок се појављује у пољу са `component: 'fastcomments'`.

#### Прикажите блок у фронтенду

Компонента блока прима податке блока, који не укључују UUID приче. `StoryblokBlock` прослеђује све пропс осим `block` регистрованој компоненти, тако да страница прослеђује UUID приче наниже као `storyUuid` пропс.

Направите компоненту за блок:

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

Ако сте пријављени у FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` вашим ID-јем станара.

Региструјте га у `src/lib/storyblok.js`. Кључ мора да одговара техничком називу блока:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регион вашег Storyblok простора: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Проследите `storyUuid` из компоненте `page` блоковима у њеном пољу `body`:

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

У рути проследите UUID приче највишем нивоу `StoryblokBlock`, и уклоните компоненту `FastComments` и њен import:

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

Компонента `page` у Storyblok-овом Next.js водичу већ приказује `<main>` елемент, тако да ruta враћа `StoryblokBlock` без омотача.

Ако је FastComments блок постављен унутар другог блока, као што је мрежа (grid), компонента тог блока такође мора да прослеђује `storyUuid` својим угњежденим `StoryblokBlock` елементима. У супротном, FastComments блок не добија UUID и не приказује ништа.