Овај корак користи Next.js App Router и [FastComments Next.js библиотеку](/guide-lib-nextjs.html), `fastcomments-nextjs`, која подржава Next.js 13 до 16 са React 18 или 19. Инсталирајте библиотеку у Next.js пројекат:

[inline-code-attrs-start title = 'Инсталирање FastComments Next.js библиотеке'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Приказ виџета на страници уноса

Страница је Server Component. Она преузима унос из Strapi-ја по slug-у и прослеђује `documentId` уноса виџету за коментаре као `urlId`. Направите `app/articles/[slug]/page.tsx`:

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` вашим tenant ID-ом.

Поставите `STRAPI_URL` и `STRAPI_API_TOKEN` у окружењу Next.js апликације, на пример у `.env.local`. Ако Public улога има `find` дозволу, уклоните `headers` опцију. Замените `https://example.com/articles/` јавним URL-ом ваших страница чланака.

- `urlId` идентификује нит коментара. Поставља се на `documentId` уноса.
- `url` је линк до странице који FastComments користи у обавештењима.
- `key` наводи React да монтира нови виџет када читалац прелази са једног уноса на други.
- `FastComments` компонента сама декларише `'use client'`, тако да се може приказати из Server Component-а без омотача.

У Next.js 14 и старијим верзијама, `params` је обичан објекат уместо Promise, и `await` на њему враћа исти објекат.

#### EU налоги

Ако је ваш FastComments налог у EU региону, додајте `region="eu"` у `FastComments` компоненту.