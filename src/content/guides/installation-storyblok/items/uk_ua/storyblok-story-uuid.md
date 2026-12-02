Content Delivery API повертає два ідентифікатори для кожної історії:

- `uuid`: унікальний ідентифікатор історії в просторі, наприклад `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: застарілий числовий ID історії. Storyblok зберігає його у відповідях API для наявних інтеграцій і рекомендує `uuid` для нових проєктів.

Використовуйте `uuid` історії як FastComments `urlId`. `full_slug` історії включає шлях батьківської папки, тому він змінюється, коли редактор редагує slug або переміщує історію до іншої папки. `uuid` не залежить від slug чи папки, тому гілка коментарів залишається прив'язаною до історії, коли її URL змінюється.

Поточна конфігурація Storyblok для Next.js використовує пакет `@storyblok/api-client` для Content Delivery API та `@storyblok/react` для рендерингу блоків:

[inline-code-attrs-start title = 'Встановлення пакетів Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API-клієнт створюється у `src/lib/storyblok.js`, як у посібнику Storyblok для Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Регіон вашого простору Storyblok: eu, us, ap, ca або cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` приймає повний slug, числовий ID або UUID історії та повертає об'єкт із властивостями `data` і `error`. Історія знаходиться в `data.story`, а її UUID — у `data.story.uuid`:

[inline-code-attrs-start title = 'Отримання UUID історії'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` повертає опубліковану версію історії. Запит `version: 'draft'` потребує токена доступу для попереднього перегляду.

Проєкти, що використовують старіший пакет `storyblok-js-client`, отримують той самий об'єкт історії з `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, у `data.story`.