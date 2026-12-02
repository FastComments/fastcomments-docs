Este ejemplo usa el Next.js App Router y la [librería de FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que soporta Next.js 13 a 16 con React 18 o 19.

[inline-code-attrs-start title = 'Instalar la librería de FastComments para Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La página siguiente es un componente de servidor para la ruta `/blog/[slug]`. Asume que las publicaciones del blog son stories en una carpeta con el slug `blog`, por lo que el slug completo de una publicación es `blog/<slug>`. Renderiza el contenido de la story con `StoryblokBlock` y luego el widget de comentarios, con el UUID de la story como `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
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

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Si ha iniciado sesión en FastComments, el fragmento anterior contiene su ID de tenant. De lo contrario, reemplace `demo` con su ID de tenant.

Notas sobre el ejemplo:

- El componente `FastComments` declara `'use client'` por sí mismo, por lo que puede renderizarse desde un componente de servidor sin un envoltorio.
- El cliente de la API de Storyblok se ejecuta solo en el servidor en esta página, por lo que el token de acceso no se envía al navegador y `STORYBLOK_DELIVERY_API_TOKEN` no necesita el prefijo `NEXT_PUBLIC_`.
- La prop `key` hace que React monte un nuevo widget cuando el lector navega de una story a otra.
- `params` es una promesa en Next.js 15 y posteriores. En Next.js 13 y 14 es un objeto simple, y `await` sobre él devuelve el mismo objeto.
- Para cuentas en la región de la UE, añada `region="eu"` al componente `FastComments`. Esta configuración es independiente de la región del espacio de Storyblok.

El widget de comentarios usa la URL de la página actual como enlace para los correos de notificación y la página de moderación. Para vincular los comentarios a una URL diferente, pase una prop `url`. Vea [Cómo se vinculan los comentarios a páginas y artículos](/guide-customizations-and-configuration.html#url-id).

Para aplicaciones React que no usan Next.js, la [librería de React](/guide-lib-react.html) proporciona el componente `FastCommentsCommentWidget`, que toma las mismas props `tenantId` y `urlId`.

Para permitir que los editores elijan qué stories tienen comentarios y dónde aparece el widget en la story, renderice el widget desde un bloque en su lugar, como se describe en [Añadir un bloque de FastComments para editores](#storyblok-fastcomments-block).