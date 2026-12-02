Вместо рендеринга виджета на каждой истории маршрута фронтенд может рендерить его из блока. Редакторы добавляют блок в те истории, где должны быть комментарии, в позицию, где комментарии должны отображаться. Это заменяет компонент `FastComments` на странице из раздела [Добавление виджета в Next.js](#storyblok-nextjs).

#### Создание блока в Storyblok

1. В вашем пространстве Storyblok откройте Block Library и выберите + New Block.
2. Выберите тип блока Nestable.
3. Введите `fastcomments` в качестве технического имени. Блоку не нужны поля.

Затем редакторы могут добавить блок в поле blocks истории, например в поле `body` контент-типа `page`, в Visual Editor. В ответе API блок появляется в поле с `component: 'fastcomments'`.

#### Рендеринг блока во фронтенде

Компонент блока получает данные блока, которые не включают UUID истории. `StoryblokBlock` передает все пропсы, кроме `block`, зарегистрированному компоненту, поэтому страница передает UUID истории вниз как проп `storyUuid`.

Создайте компонент для блока:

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

Если вы вошли в FastComments, приведенный выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Зарегистрируйте его в `src/lib/storyblok.js`. Ключ должен совпадать с техническим именем блока:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регион вашего пространства Storyblok: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Передайте `storyUuid` из компонента `page` в блоки его поля `body`:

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

В маршруте передайте UUID истории в верхнеуровневый `StoryblokBlock` и удалите компонент `FastComments` и его импорт:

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

Компонент `page` в руководстве Storyblok по Next.js уже рендерит элемент `<main>`, поэтому маршрут возвращает `StoryblokBlock` без обертки.

Если блок FastComments размещен внутри другого блока, например сетки, компонент этого блока также должен передавать `storyUuid` в свои вложенные элементы `StoryblokBlock`. Иначе блок FastComments не получит UUID и ничего не отрендерит.