Ovaj korak koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 s React 18 ili 19. Instalirajte biblioteku u Next.js projekt:

[inline-code-attrs-start title = 'Instalirajte FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Prikaz widgeta na stranici unosa

Stranica je Server Component. Dohvaća unos iz Strapi-ja po slugu i prosljeđuje `documentId` unosa widgetu za komentare kao `urlId`. Kreirajte `app/articles/[slug]/page.tsx`:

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Postavite `STRAPI_URL` i `STRAPI_API_TOKEN` u okruženju Next.js aplikacije, na primjer u `.env.local`. Ako javna (Public) rola ima `find` dozvolu, uklonite opciju `headers`. Zamijenite `https://example.com/articles/` javnim URL-om vaših stranica članaka.

- `urlId` identificira nit komentara. Postavlja se na `documentId` unosa.
- `url` je poveznica na stranicu koju FastComments koristi u obavijestima.
- `key` natjera React da montira novi widget kada čitatelj prijeđe s jednog unosa na drugi.
- Komponenta `FastComments` sama deklarira `'use client'`, pa se može renderirati iz Server Componente bez omotača.

U Next.js 14 i ranijim verzijama, `params` je običan objekt umjesto Promise-a, a `await` na njemu vraća isti objekt.

#### EU računi

Ako je vaš FastComments račun u EU regiji, dodajte `region="eu"` komponenti `FastComments`.