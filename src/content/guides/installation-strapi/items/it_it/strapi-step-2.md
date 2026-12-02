Questo passaggio utilizza il Next.js App Router e la [libreria FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, che supporta Next.js da 13 a 16 con React 18 o 19. Installa la libreria nel progetto Next.js:

[inline-code-attrs-start title = 'Installa la libreria FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Renderizzare il Widget nella Pagina dell'Articolo

La pagina è un Server Component. Recupera l'articolo da Strapi tramite slug e passa il `documentId` dell'articolo al widget dei commenti come `urlId`. Crea `app/articles/[slug]/page.tsx`:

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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Imposta `STRAPI_URL` e `STRAPI_API_TOKEN` nell'ambiente dell'app Next.js, ad esempio in `.env.local`. Se il ruolo Public ha il permesso `find`, rimuovi l'opzione `headers`. Sostituisci `https://example.com/articles/` con l'URL pubblico delle pagine dei tuoi articoli.

- `urlId` identifica il thread dei commenti. È impostato sul `documentId` dell'articolo.
- `url` è il link alla pagina che FastComments utilizza nelle notifiche.
- `key` fa sì che React monti un nuovo widget quando il lettore passa da un articolo a un altro.
- Il componente `FastComments` dichiara `'use client'` al suo interno, quindi può essere renderizzato da un Server Component senza un wrapper.

In Next.js 14 e versioni precedenti, `params` è un oggetto semplice invece di una Promise, e `await` su di esso restituisce lo stesso oggetto.

#### Account EU

Se il tuo account FastComments si trova nella regione EU, aggiungi `region="eu"` al componente `FastComments`.