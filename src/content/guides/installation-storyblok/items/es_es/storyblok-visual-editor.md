El Visual Editor carga la URL de vista previa del frontend, configurada en Settings > Visual Editor, en un iframe. Storyblok requiere que la vista previa se sirva a través de HTTPS. El widget de FastComments se ejecuta en esa página igual que en el sitio público, por lo que está sujeto a la misma verificación de dominio.

Hay dos formas de manejar el widget en el Visual Editor.

#### Mostrar el Widget en el Visual Editor

Añade el dominio de la URL de vista previa a la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta de FastComments. El widget en la vista previa carga el mismo hilo que la página pública, porque el `urlId` es el UUID de la historia en ambos lugares. Los comentarios publicados desde la vista previa son comentarios reales en ese hilo.

#### Ocultar el Widget en el Visual Editor

El Visual Editor añade parámetros de consulta a la URL de vista previa, incluyendo `_storyblok`, que contiene el ID numérico de la historia que se está editando. El frontend puede comprobar este parámetro y omitir el widget. En la ruta de [Add a FastComments Block for Editors](#storyblok-fastcomments-block), omitir `storyUuid` hace que el bloque no renderice nada:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Leer `searchParams` hace que Next.js renderice la página en tiempo de solicitud en lugar de en tiempo de compilación. Si la vista previa se ejecuta como un despliegue separado, se puede comprobar en su lugar una variable de entorno configurada solo en ese despliegue, lo que mantiene las páginas públicas estáticas.

Este ejemplo solo muestra el manejo de comentarios. La carga de contenido borrador y las actualizaciones en vivo en el Visual Editor se tratan en la [guía de vista previa visual de Next.js de Storyblok](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).