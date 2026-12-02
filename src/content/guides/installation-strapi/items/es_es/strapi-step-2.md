Este paso usa el Next.js App Router y la [librería FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que soporta Next.js 13 a 16 con React 18 o 19. Instala la librería en el proyecto de Next.js:

[inline-code-attrs-start title = 'Instalar la librería FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Renderizar el Widget en la Página de la Entrada

La página es un Server Component. Obtiene la entrada de Strapi por slug y pasa el `documentId` de la entrada al widget de comentarios como `urlId`. Crea `app/articles/[slug]/page.tsx`:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` por tu ID de tenant.

Configura `STRAPI_URL` y `STRAPI_API_TOKEN` en el entorno de la aplicación de Next.js, por ejemplo en `.env.local`. Si el rol Public tiene el permiso `find`, elimina la opción `headers`. Reemplaza `https://example.com/articles/` por la URL pública de tus páginas de artículos.

- `urlId` identifica el hilo de comentarios. Se establece con el `documentId` de la entrada.
- `url` es el enlace a la página que FastComments usa en las notificaciones.
- `key` hace que React monte un nuevo widget cuando el lector navega de una entrada a otra.
- El componente `FastComments` declara `'use client'` por sí mismo, por lo que puede renderizarse desde un Server Component sin un contenedor.

En Next.js 14 y versiones anteriores, `params` es un objeto plano en lugar de una Promise, y hacer `await` sobre él devuelve el mismo objeto.

#### Cuentas de la UE

Si tu cuenta de FastComments está en la región de la UE, añade `region="eu"` al componente `FastComments`.