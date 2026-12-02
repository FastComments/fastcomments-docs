Este ejemplo usa el Next.js App Router y la [librería FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que soporta Next.js 13 a 16 con React 18 o 19.

[inline-code-attrs-start title = 'Instalar la librería FastComments para Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La página siguiente es un server component para la ruta `/blog/[slug]`. Obtiene la entrada con la función `getPostBySlug` del paso anterior y renderiza el widget de comentarios con el ID de la entrada como `urlId`:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Si ha iniciado sesión en FastComments, el fragmento anterior contiene su tenant ID. De lo contrario, reemplace `demo` con su tenant ID.

Notas sobre el ejemplo:

- El componente `FastComments` declara `'use client'` por sí mismo, por lo que puede renderizarse desde un server component sin un envoltorio.
- El cliente de Contentful se ejecuta solo en el servidor en esta página, por lo que el token de acceso no se envía al navegador y las variables de entorno no necesitan el prefijo `NEXT_PUBLIC_`.
- La prop `key` hace que React monte un nuevo widget cuando el lector navega de una entrada a otra.
- `params` es una promesa en Next.js 15 y posteriores. En Next.js 13 y 14 es un objeto plano, y `await` sobre él devuelve el mismo objeto.
- Para cuentas en la región de la UE, añada `region="eu"` al componente.

El widget de comentarios usa la URL actual de la página como enlace para los correos de notificación y la página de moderación. Para vincular los comentarios a una URL diferente, pase una prop `url`. Vea [Cómo se vinculan los comentarios a las páginas y artículos](/guide-customizations-and-configuration.html#url-id).

Para aplicaciones React que no usan Next.js, la [librería React](/guide-lib-react.html) proporciona el componente `FastCommentsCommentWidget`, que toma las mismas props `tenantId` y `urlId`.