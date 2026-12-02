Ta korak uporablja Next.js App Router in [knjižnico FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, ki podpira Next.js 13 do 16 z React 18 ali 19. Namestite knjižnico v projekt Next.js:

[inline-code-attrs-start title = 'Namestitev knjižnice FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Prikaz widgeta na strani vnosa

Stran je Server Component. Pridobi vnos iz Strapi po slug in podaja `documentId` vnosa widgetu za komentarje kot `urlId`. Ustvarite `app/articles/[slug]/page.tsx`:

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

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

Nastavite `STRAPI_URL` in `STRAPI_API_TOKEN` v okolju aplikacije Next.js, na primer v `.env.local`. Če ima vloga Public dovoljenje `find`, odstranite možnost `headers`. Zamenjajte `https://example.com/articles/` z javnim URL-jem vaših strani člankov.

- `urlId` identificira nit komentarjev. Nastavljen je na `documentId` vnosa.
- `url` je povezava do strani, ki jo FastComments uporablja v obvestilih.
- `key` povzroči, da React namesti nov widget, ko bralec preide z enega vnosa na drugega.
- Komponenta `FastComments` sama deklarira `'use client'`, zato jo je mogoče upodobiti iz Server Component brez ovoja.

V Next.js 14 in starejših je `params` običajen objekt namesto Promise, `await` nanj pa vrne isti objekt.

#### EU računi

Če je vaš račun FastComments v regiji EU, dodajte `region="eu"` komponenti `FastComments`.