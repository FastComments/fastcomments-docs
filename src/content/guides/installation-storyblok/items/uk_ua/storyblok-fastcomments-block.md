Замість рендерингу віджета на кожній історії маршруту фронтенд може рендерити його з блоку. Редактори додають блок до історій, які мають містити коментарі, у позицію, де коментарі мають з'являтися. Це замінює компонент `FastComments` на сторінці з розділу [Додайте віджет у Next.js](#storyblok-nextjs).

#### Створіть блок у Storyblok

1. У вашому просторі Storyblok відкрийте Block Library і виберіть + New Block.
2. Виберіть тип блоку Nestable.
3. Введіть `fastcomments` як технічну назву. Блок не потребує полів.

Потім редактори можуть додати блок до поля blocks історії, наприклад поля `body` типу вмісту `page`, у Visual Editor. У відповіді API блок з'являється в полі з `component: 'fastcomments'`.

#### Рендеріть блок у фронтенді

Компонент блоку отримує дані блоку, які не містять UUID історії. `StoryblokBlock` передає будь-які пропси, крім `block`, зареєстрованому компоненту, тому сторінка передає UUID історії вниз як проп `storyUuid`.

Створіть компонент для блоку:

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

Якщо ви увійшли в FastComments, фрагмент вище містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Зареєструйте його в `src/lib/storyblok.js`. Ключ має збігатися з технічною назвою блоку:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регіон вашого простору Storyblok: eu, us, ap, ca або cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Передайте `storyUuid` з компонента `page` до блоків у його полі `body`:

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

У маршруті передайте UUID історії до верхньорівневого `StoryblokBlock` і видаліть компонент `FastComments` та його імпорт:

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

Компонент `page` у посібнику Storyblok з Next.js вже рендерить елемент `<main>`, тому маршрут повертає `StoryblokBlock` без обгортки.

Якщо блок FastComments розміщено всередині іншого блоку, наприклад сітки, компонент цього блоку також має передавати `storyUuid` до своїх вкладених елементів `StoryblokBlock`. Інакше блок FastComments не отримає UUID і нічого не відрендерить.