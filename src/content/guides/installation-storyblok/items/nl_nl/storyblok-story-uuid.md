De Content Delivery API geeft twee identificatiegegevens terug voor elk verhaal:

- `uuid`: de unieke identificatie van het verhaal in de space, bijvoorbeeld `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: het legacy numerieke verhaal-ID. Storyblok houdt dit bij in API-responses voor bestaande integraties en raadt `uuid` aan voor nieuwe projecten.

Gebruik de `uuid` van het verhaal als FastComments `urlId`. De `full_slug` van een verhaal bevat het pad van de bovenliggende map, dus deze verandert wanneer een redacteur de slug bewerkt of het verhaal naar een andere map verplaatst. De `uuid` is niet afhankelijk van de slug of de map, dus de commentaardraad blijft aan het verhaal gekoppeld wanneer de URL verandert.

Storyblok's huidige Next.js-setup gebruikt het `@storyblok/api-client`-pakket voor de Content Delivery API en `@storyblok/react` om blokken te renderen:

[inline-code-attrs-start title = 'Installeer de Storyblok-pakketten'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

De API-client wordt aangemaakt in `src/lib/storyblok.js`, zoals in Storyblok's Next.js-gids:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // De regio van je Storyblok space: eu, us, ap, ca, of cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` accepteert de volledige slug, het numerieke ID of de UUID van een verhaal, en geeft een object terug met de eigenschappen `data` en `error`. Het verhaal staat in `data.story`, en de UUID is `data.story.uuid`:

[inline-code-attrs-start title = 'Lees de verhaal-UUID'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` geeft de gepubliceerde versie van het verhaal terug. Het opvragen van `version: 'draft'` vereist een preview access token.

Projecten die het oudere `storyblok-js-client`-pakket gebruiken, krijgen hetzelfde verhaalobject via `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, in `data.story`.