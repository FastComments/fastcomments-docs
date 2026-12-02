Content Delivery API vrne dva identifikatorja za vsako zgodbo:

- `uuid`: enolični identifikator zgodbe v prostoru, na primer `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: zastareli numerični ID zgodbe. Storyblok ga ohranja v odgovorih API-ja za obstoječe integracije in priporoča `uuid` za nove projekte.

Uporabite `uuid` zgodbe kot FastComments `urlId`. `full_slug` zgodbe vključuje pot starševske mape, zato se spremeni, ko urejevalnik spremeni slug ali premakne zgodbo v drugo mapo. `uuid` ni odvisen od sluga ali mape, tako da niti nit komentarjev ostane povezana s zgodbo, ko se njen URL spremeni.

Storyblokova trenutna nastavitev za Next.js uporablja paket `@storyblok/api-client` za Content Delivery API in `@storyblok/react` za izrisovanje blokov:

[inline-code-attrs-start title = 'Namestite pakete Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Odjemalec API-ja je ustvarjen v `src/lib/storyblok.js`, kot v Storyblokovem vodniku za Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regija vašega Storyblok prostora: eu, us, ap, ca ali cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` sprejme polni slug zgodbe, numerični ID ali UUID in vrne objekt s lastnostma `data` in `error`. Zgodba je v `data.story`, njen UUID pa v `data.story.uuid`:

[inline-code-attrs-start title = 'Preberite UUID zgodbe'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` vrne objavljeno različico zgodbe. Zahteva `version: 'draft'` zahteva žeton za predogled.

Projekti, ki uporabljajo starejši paket `storyblok-js-client`, dobijo isti objekt zgodbe iz `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, v `data.story`.