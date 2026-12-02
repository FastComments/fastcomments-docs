La Content Delivery API devuelve dos identificadores para cada historia:

- `uuid`: el identificador único de la historia en el espacio, por ejemplo `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: el ID numérico heredado de la historia. Storyblok lo mantiene en las respuestas de la API para las integraciones existentes y recomienda `uuid` para nuevos proyectos.

Usa el `uuid` de la historia como `urlId` de FastComments. El `full_slug` de una historia incluye la ruta de su carpeta padre, por lo que cambia cuando un editor modifica el slug o mueve la historia a otra carpeta. El `uuid` no depende del slug ni de la carpeta, por lo que el hilo de comentarios permanece vinculado a la historia cuando su URL cambia.

La configuración actual de Next.js de Storyblok usa el paquete `@storyblok/api-client` para la Content Delivery API y `@storyblok/react` para renderizar los bloques:

[inline-code-attrs-start title = 'Instalar los paquetes de Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

El cliente de la API se crea en `src/lib/storyblok.js`, como en la guía de Next.js de Storyblok:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La región de tu espacio de Storyblok: eu, us, ap, ca o cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` acepta el slug completo de una historia, su ID numérico o su UUID, y devuelve un objeto con las propiedades `data` y `error`. La historia está en `data.story`, y su UUID es `data.story.uuid`:

[inline-code-attrs-start title = 'Leer el UUID de la historia'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` devuelve la versión publicada de la historia. Solicitar `version: 'draft'` requiere un token de acceso de vista previa.

Los proyectos que usan el paquete anterior `storyblok-js-client` obtienen el mismo objeto de historia desde `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, en `data.story`.