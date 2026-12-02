En lugar de renderizar el widget en cada historia de una ruta, el frontend puede renderizarlo desde un bloque. Los editores añaden el bloque a las historias que deben tener comentarios, en la posición donde deben aparecer los comentarios. Esto reemplaza el componente `FastComments` en la página de [Add the Widget in Next.js](#storyblok-nextjs).

#### Crear el bloque en Storyblok

1. En tu espacio de Storyblok, abre la Block Library y selecciona + New Block.
2. Elige el tipo de bloque Nestable.
3. Introduce `fastcomments` como el nombre técnico. El bloque no necesita campos.

Los editores pueden entonces añadir el bloque al campo de bloques de una historia, como el campo `body` del tipo de contenido `page`, en el Visual Editor. En la respuesta de la API, el bloque aparece en el campo con `component: 'fastcomments'`.

#### Renderizar el bloque en el frontend

Un componente de bloque recibe los datos del bloque, que no incluyen el UUID de la historia. `StoryblokBlock` pasa cualquier prop distinta de `block` al componente registrado, por lo que la página pasa el UUID de la historia hacia abajo como una prop `storyUuid`.

Crea el componente para el bloque:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` con tu ID de tenant.

Regístralo en `src/lib/storyblok.js`. La clave debe coincidir con el nombre técnico del bloque:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // La región de tu espacio de Storyblok: eu, us, ap, ca o cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Pasa `storyUuid` desde el componente `page` a los bloques en su campo `body`:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

En la ruta, pasa el UUID de la historia al `StoryblokBlock` de nivel superior, y elimina el componente `FastComments` y su importación:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

El componente `page` en la guía de Next.js de Storyblok ya renderiza un elemento `<main>`, por lo que la ruta devuelve `StoryblokBlock` sin un contenedor.

Si el bloque de FastComments se coloca dentro de otro bloque, como una cuadrícula, el componente de ese bloque también debe pasar `storyUuid` a sus elementos `StoryblokBlock` anidados. De lo contrario, el bloque de FastComments no recibe ningún UUID y no renderiza nada.