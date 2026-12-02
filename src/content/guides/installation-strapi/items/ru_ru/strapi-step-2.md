Этот шаг использует Next.js App Router и [библиотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, которая поддерживает Next.js 13–16 с React 18 или 19. Установите библиотеку в проект Next.js:

[inline-code-attrs-start title = 'Установка библиотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Отображение виджета на странице записи

Страница является серверным компонентом (Server Component). Она получает запись из Strapi по slug и передаёт `documentId` записи в виджет комментариев как `urlId`. Создайте файл `app/articles/[slug]/page.tsx`:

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

Если вы вошли в FastComments, приведённый выше фрагмент кода содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Установите `STRAPI_URL` и `STRAPI_API_TOKEN` в окружении приложения Next.js, например в `.env.local`. Если у роли Public есть разрешение `find`, удалите опцию `headers`. Замените `https://example.com/articles/` на публичный URL ваших страниц статей.

- `urlId` идентифицирует ветку комментариев. В качестве значения используется `documentId` записи.
- `url` — это ссылка на страницу, которую FastComments использует в уведомлениях.
- `key` заставляет React монтировать новый виджет, когда читатель переходит от одной записи к другой.
- Компонент `FastComments` сам объявляет `'use client'`, поэтому его можно рендерить из серверного компонента без обёртки.

В Next.js 14 и более ранних версиях `params` является обычным объектом, а не Promise, и `await` возвращает тот же объект.

#### Аккаунты в регионе EU

Если ваш аккаунт FastComments находится в регионе EU, добавьте `region="eu"` в компонент `FastComments`.