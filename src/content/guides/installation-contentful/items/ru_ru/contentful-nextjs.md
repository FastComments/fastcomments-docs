В этом примере используется Next.js App Router и [библиотека FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, которая поддерживает Next.js с 13 по 16 версию с React 18 или 19.

[inline-code-attrs-start title = 'Установка библиотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страница ниже — это серверный компонент для маршрута `/blog/[slug]`. Она получает запись с помощью функции `getPostBySlug` из предыдущего шага и рендерит виджет комментариев с идентификатором записи в качестве `urlId`:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Если вы вошли в FastComments, приведённый выше фрагмент кода содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Примечания к примеру:

- Компонент `FastComments` сам объявляет `'use client'`, поэтому его можно рендерить из серверного компонента без обёртки.
- Клиент Contentful работает только на сервере на этой странице, поэтому токен доступа не отправляется в браузер, и переменным окружения не нужен префикс `NEXT_PUBLIC_`.
- Проп `key` заставляет React монтировать новый виджет, когда читатель переходит от одной записи к другой.
- `params` — это промис в Next.js 15 и новее. В Next.js 13 и 14 это обычный объект, и `await` на нём возвращает тот же объект.
- Для аккаунтов в регионе EU добавьте `region="eu"` к компоненту.

Виджет комментариев использует текущий URL страницы в качестве ссылки в письмах с уведомлениями и на странице модерации. Чтобы привязать комментарии к другому URL, передайте проп `url`. См. [Как комментарии привязываются к страницам и статьям](/guide-customizations-and-configuration.html#url-id).

Для React-приложений, не использующих Next.js, [библиотека React](/guide-lib-react.html) предоставляет компонент `FastCommentsCommentWidget`, который принимает те же пропсы `tenantId` и `urlId`.