Цей крок використовує Next.js App Router та [бібліотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, яка підтримує Next.js 13–16 з React 18 або 19. Встановіть бібліотеку у проєкт Next.js:

[inline-code-attrs-start title = 'Встановлення бібліотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Відображення віджета на сторінці запису

Сторінка є Server Component. Вона отримує запис зі Strapi за slug і передає `documentId` запису у віджет коментарів як `urlId`. Створіть `app/articles/[slug]/page.tsx`:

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

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Встановіть `STRAPI_URL` та `STRAPI_API_TOKEN` у середовищі застосунку Next.js, наприклад у `.env.local`. Якщо роль Public має дозвіл `find`, видаліть опцію `headers`. Замініть `https://example.com/articles/` на публічну URL-адресу ваших сторінок статей.

- `urlId` ідентифікує гілку коментарів. Він встановлюється на `documentId` запису.
- `url` — це посилання на сторінку, яке FastComments використовує у сповіщеннях.
- `key` змушує React змонтувати новий віджет, коли читач переходить від одного запису до іншого.
- Компонент `FastComments` сам оголошує `'use client'`, тому його можна відображати з Server Component без обгортки.

У Next.js 14 і раніших `params` є звичайним об'єктом замість Promise, і `await` над ним повертає той самий об'єкт.

#### Облікові записи EU

Якщо ваш обліковий запис FastComments знаходиться в регіоні EU, додайте `region="eu"` до компонента `FastComments`.