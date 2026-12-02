Ovaj korak koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 sa React 18 ili 19. Instalirajte biblioteku u Next.js projekat:

[inline-code-attrs-start title = 'Instalirajte FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Prikaz widgeta na stranici unosa

Stranica je Server Component. Ona dohvata unos iz Strapi-ja po slug-u i prosleđuje `documentId` unosa widgetu za komentare kao `urlId`. Napravite `app/articles/[slug]/page.tsx`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Podesite `STRAPI_URL` i `STRAPI_API_TOKEN` u okruženju Next.js aplikacije, na primer u `.env.local`. Ako Public rola ima `find` dozvolu, uklonite opciju `headers`. Zamenite `https://example.com/articles/` javnim URL-om vaših stranica članaka.

- `urlId` identifikuje nit komentara. Postavlja se na `documentId` unosa.
- `url` je link do stranice koji FastComments koristi u notifikacijama.
- `key` navodi React da montira novi widget kada čitalac pređe sa jednog unosa na drugi.
- Komponenta `FastComments` sama deklariše `'use client'`, tako da se može renderovati iz Server Component-e bez omotača.

U Next.js 14 i ranijim verzijama, `params` je običan objekat umesto Promise, i `await` nad njim vraća isti objekat.

#### EU nalozi

Ako je vaš FastComments nalog u EU regionu, dodajte `region="eu"` komponenti `FastComments`.