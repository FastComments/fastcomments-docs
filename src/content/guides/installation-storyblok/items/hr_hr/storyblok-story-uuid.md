Content Delivery API vraća dva identifikatora za svaku priču:

- `uuid`: jedinstveni identifikator priče u prostoru, na primjer `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: stari numerički ID priče. Storyblok ga zadržava u API odgovorima radi postojećih integracija i preporučuje `uuid` za nove projekte.

Koristite `uuid` priče kao FastComments `urlId`. `full_slug` priče uključuje putanju nadređene mape, pa se mijenja kada urednik promijeni slug ili premjesti priču u drugu mapu. `uuid` ne ovisi o slugu ni o mapi, pa niz komentara ostaje vezan uz priču kada se njezin URL promijeni.

Storyblokova trenutna Next.js postavka koristi paket `@storyblok/api-client` za Content Delivery API i `@storyblok/react` za renderiranje blokova:

[inline-code-attrs-start title = 'Instalirajte Storyblok pakete'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API klijent se stvara u `src/lib/storyblok.js`, kao u Storyblokovom Next.js vodiču:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regija vašeg Storyblok prostora: eu, us, ap, ca ili cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` prima puni slug priče, numerički ID ili UUID te vraća objekt sa svojstvima `data` i `error`. Priča se nalazi u `data.story`, a njezin UUID je `data.story.uuid`:

[inline-code-attrs-start title = 'Pročitajte UUID priče'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` vraća objavljenu verziju priče. Zahtijevanje `version: 'draft'` zahtijeva token za pregled (preview access token).

Projekti koji koriste stariji paket `storyblok-js-client` dobivaju isti objekt priče iz `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, u `data.story`.