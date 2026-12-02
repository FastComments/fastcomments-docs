Вместо да рендира уиджета на всяка история от маршрут, фронтендът може да го рендира от блок. Редакторите добавят блока към историите, които трябва да имат коментари, на позицията, където коментарите трябва да се появят. Това заменя компонента `FastComments` в страницата от [Добавяне на уиджета в Next.js](#storyblok-nextjs).

#### Създаване на блока в Storyblok

1. Във вашия Storyblok пространство отворете Block Library и изберете + New Block.
2. Изберете типа блок Nestable.
3. Въведете `fastcomments` като техническо име. Блокът не се нуждае от полета.

Редакторите могат след това да добавят блока към полето с блокове на история, например полето `body` на типа съдържание `page`, във Visual Editor. В API отговора блокът се появява в полето с `component: 'fastcomments'`.

#### Рендериране на блока във фронтенда

Компонентът на блок получава данните на блока, които не включват UUID на историята. `StoryblokBlock` предава всички пропърта освен `block` на регистрирания компонент, така че страницата предава UUID на историята надолу като проп `storyUuid`.

Създайте компонента за блока:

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

Ако сте влезли в FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Регистрирайте го в `src/lib/storyblok.js`. Ключът трябва да съвпада с техническото име на блока:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регионът на вашето Storyblok пространство: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Предайте `storyUuid` от компонента `page` към блоковете в полето му `body`:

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

В маршрута предайте UUID на историята към най-горния `StoryblokBlock` и премахнете компонента `FastComments` и неговия импорт:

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

Компонентът `page` в ръководството на Storyblok за Next.js вече рендира елемент `<main>`, така че маршрутът връща `StoryblokBlock` без обвивка.

Ако блокът FastComments е поставен в друг блок, например мрежа (grid), компонентът на този блок също трябва да предава `storyUuid` на вложените си елементи `StoryblokBlock`. В противен случай блокът FastComments не получава UUID и не рендира нищо.