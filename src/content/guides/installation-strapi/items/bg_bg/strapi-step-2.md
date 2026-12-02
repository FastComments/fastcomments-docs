Тази стъпка използва Next.js App Router и [FastComments Next.js библиотеката](/guide-lib-nextjs.html), `fastcomments-nextjs`, която поддържа Next.js 13 до 16 с React 18 или 19. Инсталирайте библиотеката в Next.js проекта:

[inline-code-attrs-start title = 'Инсталиране на FastComments Next.js библиотеката'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Показване на уиджета на страницата със записа

Страницата е Server Component. Тя извлича записа от Strapi по slug и предава `documentId` на записа към уиджета за коментари като `urlId`. Създайте `app/articles/[slug]/page.tsx`:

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

Ако сте влезли във FastComments, кодът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Задайте `STRAPI_URL` и `STRAPI_API_TOKEN` в средата на Next.js приложението, например в `.env.local`. Ако ролята Public има разрешението `find`, премахнете опцията `headers`. Заменете `https://example.com/articles/` с публичния URL на вашите страници със статии.

- `urlId` идентифицира нишката с коментари. Тя е зададена на `documentId` на записа.
- `url` е линкът към страницата, който FastComments използва в известията.
- `key` кара React да монтира нов уиджет, когато читателят премине от един запис към друг.
- Компонентът `FastComments` сам декларира `'use client'`, така че може да се рендерира от Server Component без обвивка.

В Next.js 14 и по-стари версии `params` е обикновен обект вместо Promise, а `await` върху него връща същия обект.

#### EU акаунти

Ако вашият FastComments акаунт е в EU региона, добавете `region="eu"` към компонента `FastComments`.