Este paso usa el Next.js App Router y la [librería de FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que soporta Next.js 13 a 16 con React 18 o 19. Instala la librería y el cliente de Sanity en el proyecto de Next.js:

[inline-code-attrs-start title = 'Instalar paquetes'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Renderizar el widget en la página de la publicación

La página es un Server Component. Consulta la publicación desde Sanity por slug y pasa el `_id` de la publicación al widget de comentarios como `urlId`. Crea `app/posts/[slug]/page.tsx`, usando el cliente del Paso 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento de código anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` con tu ID de tenant.

El ejemplo importa el cliente desde `sanity/client.ts` en la raíz del proyecto. Ajusta la ruta de importación a la ubicación de tu archivo de cliente. Reemplaza `https://example.com/posts/` con la URL pública de tus páginas de publicaciones.

- `urlId` identifica el hilo de comentarios. Se establece con el `_id` de la publicación.
- `url` es el enlace a la página que FastComments usa en las notificaciones.
- `key` hace que React monte un nuevo widget cuando el lector navega de una publicación a otra.
- El componente `FastComments` declara `'use client'` por sí mismo, por lo que puede renderizarse desde un Server Component sin un envoltorio.

En Next.js 14 y versiones anteriores, `params` es un objeto plano en lugar de una Promise, y hacer `await` sobre él devuelve el mismo objeto.

#### Cuentas de la UE

Si tu cuenta de FastComments está en la región de la UE, añade `region="eu"` al componente `FastComments`.