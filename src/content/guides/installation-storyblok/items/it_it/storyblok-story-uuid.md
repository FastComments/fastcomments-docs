La Content Delivery API restituisce due identificatori per ogni storia:

- `uuid`: l'identificatore univoco della storia nello spazio, ad esempio `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: l'ID numerico legacy della storia. Storyblok lo mantiene nelle risposte API per le integrazioni esistenti e raccomanda `uuid` per i nuovi progetti.

Usa l'`uuid` della storia come `urlId` di FastComments. Il `full_slug` di una storia include il percorso della sua cartella padre, quindi cambia quando un editor modifica lo slug o sposta la storia in un'altra cartella. L'`uuid` non dipende dallo slug o dalla cartella, quindi il thread dei commenti resta collegato alla storia quando il suo URL cambia.

La configurazione attuale di Storyblok per Next.js usa il pacchetto `@storyblok/api-client` per la Content Delivery API e `@storyblok/react` per il rendering dei blocchi:

[inline-code-attrs-start title = 'Installa i pacchetti Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Il client API viene creato in `src/lib/storyblok.js`, come nella guida Next.js di Storyblok:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La regione del tuo spazio Storyblok: eu, us, ap, ca o cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` accetta lo slug completo, l'ID numerico o l'UUID di una storia e restituisce un oggetto con le proprietà `data` ed `error`. La storia si trova in `data.story`, e il suo UUID è `data.story.uuid`:

[inline-code-attrs-start title = 'Leggi l\'UUID della storia'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` restituisce la versione pubblicata della storia. Richiedere `version: 'draft'` richiede un token di accesso di anteprima.

I progetti che usano il pacchetto più vecchio `storyblok-js-client` ottengono lo stesso oggetto storia da `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, in `data.story`.