Die Content Delivery API liefert zwei Kennungen für jede Story zurück:

- `uuid`: die eindeutige Kennung der Story im Space, zum Beispiel `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: die ältere numerische Story-ID. Storyblok behält sie in API-Antworten für bestehende Integrationen bei und empfiehlt `uuid` für neue Projekte.

Verwenden Sie die `uuid` der Story als FastComments `urlId`. Der `full_slug` einer Story enthält den Pfad des übergeordneten Ordners und ändert sich daher, wenn ein Redakteur den Slug bearbeitet oder die Story in einen anderen Ordner verschiebt. Die `uuid` hängt weder vom Slug noch vom Ordner ab, sodass der Kommentar-Thread an der Story bleibt, wenn sich ihre URL ändert.

Das aktuelle Next.js-Setup von Storyblok verwendet das Paket `@storyblok/api-client` für die Content Delivery API und `@storyblok/react` zum Rendern der Blöcke:

[inline-code-attrs-start title = 'Storyblok-Pakete installieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Der API-Client wird in `src/lib/storyblok.js` erstellt, wie in Storybloks Next.js-Anleitung:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Die Region Ihres Storyblok-Spaces: eu, us, ap, ca oder cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` nimmt den vollständigen Slug, die numerische ID oder die UUID einer Story entgegen und gibt ein Objekt mit den Eigenschaften `data` und `error` zurück. Die Story befindet sich in `data.story`, ihre UUID in `data.story.uuid`:

[inline-code-attrs-start title = 'Die Story-UUID auslesen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` liefert die veröffentlichte Version der Story zurück. Die Anfrage mit `version: 'draft'` erfordert ein Preview-Access-Token.

Projekte, die das ältere Paket `storyblok-js-client` verwenden, erhalten dasselbe Story-Objekt über `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })` in `data.story`.