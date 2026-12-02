Deze stap gebruikt de Next.js App Router en de [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 tot en met 16 met React 18 of 19 ondersteunt. Installeer de library in het Next.js-project:

[inline-code-attrs-start title = 'Installeer de FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Render de Widget op de Artikelpagina

De pagina is een Server Component. Het haalt het artikel op uit Strapi via de slug en geeft de `documentId` van het artikel door aan de comment-widget als `urlId`. Maak `app/articles/[slug]/page.tsx` aan:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Stel `STRAPI_URL` en `STRAPI_API_TOKEN` in de omgeving van de Next.js-app in, bijvoorbeeld in `.env.local`. Als de rol Public de `find`-permissie heeft, verwijder dan de `headers`-optie. Vervang `https://example.com/articles/` door de publieke URL van je artikelpagina's.

- `urlId` identificeert de comment-thread. Deze wordt ingesteld op de `documentId` van het artikel.
- `url` is de link naar de pagina die FastComments gebruikt in notificaties.
- `key` zorgt ervoor dat React een nieuwe widget mount wanneer de lezer van het ene artikel naar het andere navigeert.
- De `FastComments`-component declareert zelf `'use client'`, dus deze kan worden gerenderd vanuit een Server Component zonder wrapper.

In Next.js 14 en eerder is `params` een gewoon object in plaats van een Promise, en `await` erop geeft hetzelfde object terug.

#### EU-accounts

Als je FastComments-account in de EU-regio staat, voeg dan `region="eu"` toe aan de `FastComments`-component.