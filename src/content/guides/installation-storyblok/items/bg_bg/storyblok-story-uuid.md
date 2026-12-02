Content Delivery API връща два идентификатора за всяка история:

- `uuid`: уникалният идентификатор на историята в пространството, например `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: старият числов идентификатор на историята. Storyblok го запазва в API отговорите за съществуващите интеграции и препоръчва `uuid` за нови проекти.

Използвайте `uuid` на историята като FastComments `urlId`. `full_slug` на историята включва пътя на родителската ѝ папка, така че се променя, когато редактор промени слъга или премести историята в друга папка. `uuid` не зависи от слъга или папката, така че нишката с коментари остава свързана към историята, когато URL адресът ѝ се промени.

Текущата настройка на Storyblok за Next.js използва пакета `@storyblok/api-client` за Content Delivery API и `@storyblok/react` за рендиране на блоковете:

[inline-code-attrs-start title = 'Инсталиране на Storyblok пакетите'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API клиентът се създава в `src/lib/storyblok.js`, както в ръководството на Storyblok за Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регионът на вашето Storyblok пространство: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` приема пълния слъг, числовия идентификатор или UUID на историята и връща обект със свойства `data` и `error`. Историята е в `data.story`, а нейният UUID е `data.story.uuid`:

[inline-code-attrs-start title = 'Прочитане на UUID на историята'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` връща публикуваната версия на историята. Заявка за `version: 'draft'` изисква токен за достъп за преглед.

Проектите, които използват по-стария пакет `storyblok-js-client`, получават същия обект на историята от `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, в `data.story`.