Content Delivery API vraća dva identifikatora za svaku priču:

- `uuid`: jedinstveni identifikator priče u prostoru, na primer `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: stari numerički ID priče. Storyblok ga zadržava u API odgovorima radi postojećih integracija i preporučuje `uuid` za nove projekte.

Koristite `uuid` priče kao FastComments `urlId`. `full_slug` priče uključuje putanju njenog nadređenog foldera, tako da se menja kada urednik izmeni slug ili premesti priču u drugi folder. `uuid` ne zavisi od slug-a ni od foldera, tako da nit komentara ostaje vezana za priču kada se njen URL promeni.

Storyblok-ova trenutna Next.js podešavanja koriste paket `@storyblok/api-client` za Content Delivery API i `@storyblok/react` za renderovanje blokova:

[inline-code-attrs-start title = 'Instalirajte Storyblok pakete'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API klijent se kreira u `src/lib/storyblok.js`, kao u Storyblok-ovom Next.js vodiču:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Region vašeg Storyblok prostora: eu, us, ap, ca ili cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` prima puni slug priče, numerički ID ili UUID, i vraća objekat sa svojstvima `data` i `error`. Priča se nalazi u `data.story`, a njen UUID je `data.story.uuid`:

[inline-code-attrs-start title = 'Čitanje UUID-a priče'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` vraća objavljenu verziju priče. Zahtevanje `version: 'draft'` zahteva token za pregled (preview access token).

Projekti koji koriste stariji paket `storyblok-js-client` dobijaju isti objekat priče pozivom `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, u `data.story`.