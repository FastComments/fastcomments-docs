Content Delivery API враћа два идентификатора за сваку причу:

- `uuid`: јединствени идентификатор приче у простору, на пример `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: застарели нумерички ID приче. Storyblok га задржава у API одговорима ради постојећих интеграција и препоручује `uuid` за нове пројекте.

Користите `uuid` приче као FastComments `urlId`. `full_slug` приче укључује путању њеног родитељског фолдера, тако да се мења када уредник измени slug или премести причу у други фолдер. `uuid` не зависи од slug-а нити од фолдера, па нит коментара остаје везана за причу када се њен URL промени.

Тренутно Storyblok подешавање за Next.js користи пакет `@storyblok/api-client` за Content Delivery API и `@storyblok/react` за приказивање блокова:

[inline-code-attrs-start title = 'Инсталирајте Storyblok пакете'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API клијент се креира у `src/lib/storyblok.js`, као у Storyblok водичу за Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регион вашег Storyblok простора: eu, us, ap, ca или cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` прихвата пун slug приче, нумерички ID или UUID, и враћа објекат са својствима `data` и `error`. Прича се налази у `data.story`, а њен UUID је `data.story.uuid`:

[inline-code-attrs-start title = 'Прочитајте UUID приче'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` враћа објављену верзију приче. Захтевање `version: 'draft'` захтева токен за преглед.

Пројекти који користе старији пакет `storyblok-js-client` добијају исти објекат приче из `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, у `data.story`.