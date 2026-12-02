Dette trin bruger Next.js App Router og [FastComments Next.js-biblioteket](/guide-lib-nextjs.html), `fastcomments-nextjs`, som understøtter Next.js 13 til 16 med React 18 eller 19. Installér biblioteket i Next.js-projektet:

[inline-code-attrs-start title = 'Installér FastComments Next.js-biblioteket'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Render widgeten på indlægssiden

Siden er en Server Component. Den henter indlægget fra Strapi via slug og sender indlæggets `documentId` til kommentar-widgetten som `urlId`. Opret `app/articles/[slug]/page.tsx`:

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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Erstat ellers `demo` med dit tenant-ID.

Sæt `STRAPI_URL` og `STRAPI_API_TOKEN` i Next.js-appens miljø, for eksempel i `.env.local`. Hvis rollen Public har `find`-tilladelsen, kan du fjerne `headers`-indstillingen. Erstat `https://example.com/articles/` med den offentlige URL for dine artikelsider.

- `urlId` identificerer kommentartråden. Den sættes til indlæggets `documentId`.
- `url` er linket til siden, som FastComments bruger i notifikationer.
- `key` får React til at montere en ny widget, når læseren navigerer fra ét indlæg til et andet.
- `FastComments`-komponenten erklærer selv `'use client'`, så den kan renderes fra en Server Component uden en wrapper.

I Next.js 14 og tidligere er `params` et almindeligt objekt i stedet for en Promise, og `await` på det returnerer det samme objekt.

#### EU-konti

Hvis din FastComments-konto er i EU-regionen, skal du tilføje `region="eu"` til `FastComments`-komponenten.