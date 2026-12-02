Content Delivery API возвращает два идентификатора для каждой истории (story):

- `uuid`: уникальный идентификатор истории в пространстве, например `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: устаревший числовой идентификатор истории. Storyblok сохраняет его в ответах API для существующих интеграций и рекомендует использовать `uuid` для новых проектов.

Используйте `uuid` истории в качестве `urlId` в FastComments. `full_slug` истории включает путь родительской папки, поэтому он меняется, когда редактор изменяет slug или перемещает историю в другую папку. `uuid` не зависит от slug или папки, поэтому ветка комментариев остаётся привязанной к истории при изменении её URL.

Текущая настройка Storyblok для Next.js использует пакет `@storyblok/api-client` для Content Delivery API и `@storyblok/react` для рендеринга блоков:

[inline-code-attrs-start title = 'Установка пакетов Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API-клиент создаётся в `src/lib/storyblok.js`, как в руководстве Storyblok по Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регион вашего пространства Storyblok: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` принимает полный slug, числовой идентификатор или UUID истории и возвращает объект со свойствами `data` и `error`. История находится в `data.story`, а её UUID — в `data.story.uuid`:

[inline-code-attrs-start title = 'Получение UUID истории'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` возвращает опубликованную версию истории. Запрос `version: 'draft'` требует токен доступа для предпросмотра.

Проекты, использующие более старый пакет `storyblok-js-client`, получают тот же объект истории через `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, в `data.story`.