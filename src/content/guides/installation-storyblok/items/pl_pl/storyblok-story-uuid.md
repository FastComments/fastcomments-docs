Content Delivery API zwraca dwa identyfikatory dla każdej historii:

- `uuid`: unikalny identyfikator historii w przestrzeni, na przykład `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: starszy numeryczny identyfikator historii. Storyblok zachowuje go w odpowiedziach API dla istniejących integracji i zaleca `uuid` dla nowych projektów.

Użyj `uuid` historii jako `urlId` w FastComments. `full_slug` historii zawiera ścieżkę folderu nadrzędnego, więc zmienia się, gdy edytor zmieni slug lub przeniesie historię do innego folderu. `uuid` nie zależy od slug ani folderu, więc wątek komentarzy pozostaje przypisany do historii, gdy zmienia się jej adres URL.

Obecna konfiguracja Next.js Storyblok używa pakietu `@storyblok/api-client` dla Content Delivery API oraz `@storyblok/react` do renderowania bloków:

[inline-code-attrs-start title = 'Instalacja pakietów Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Klient API jest tworzony w `src/lib/storyblok.js`, jak w przewodniku Storyblok dla Next.js:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Region Twojej przestrzeni Storyblok: eu, us, ap, ca lub cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` przyjmuje pełny slug, numeryczny identyfikator lub UUID historii i zwraca obiekt z właściwościami `data` oraz `error`. Historia znajduje się w `data.story`, a jej UUID to `data.story.uuid`:

[inline-code-attrs-start title = 'Odczytanie UUID historii'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` zwraca opublikowaną wersję historii. Żądanie `version: 'draft'` wymaga tokenu dostępu do podglądu.

Projekty używające starszego pakietu `storyblok-js-client` otrzymują ten sam obiekt historii z `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, w `data.story`.