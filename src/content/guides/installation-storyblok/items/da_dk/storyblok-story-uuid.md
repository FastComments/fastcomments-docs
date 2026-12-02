Content Delivery API returnerer to identifikatorer for hver story:

- `uuid`: den unikke identifikator for storyen i space'et, for eksempel `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: det ældre numeriske story-ID. Storyblok bevarer det i API-svar for eksisterende integrationer og anbefaler `uuid` til nye projekter.

Brug storyens `uuid` som FastComments `urlId`. En storys `full_slug` inkluderer stien til dens overordnede mappe, så den ændres, når en redaktør redigerer slug'en eller flytter storyen til en anden mappe. `uuid` afhænger ikke af slug'en eller mappen, så kommentartråden forbliver knyttet til storyen, når dens URL ændres.

Storybloks nuværende Next.js-opsætning bruger `@storyblok/api-client`-pakken til Content Delivery API og `@storyblok/react` til at rendere blocks:

[inline-code-attrs-start title = 'Installer Storyblok-pakkerne'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API-klienten oprettes i `src/lib/storyblok.js`, som i Storybloks Next.js-guide:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Regionen for dit Storyblok space: eu, us, ap, ca eller cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` tager en storys fulde slug, numeriske ID eller UUID og returnerer et objekt med egenskaberne `data` og `error`. Storyen findes i `data.story`, og dens UUID er `data.story.uuid`:

[inline-code-attrs-start title = 'Læs storyens UUID'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` returnerer den publicerede version af storyen. Anmodning om `version: 'draft'` kræver en preview access token.

Projekter, der bruger den ældre `storyblok-js-client`-pakke, får det samme story-objekt fra `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, i `data.story`.