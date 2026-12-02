Этот шаг использует Next.js App Router и [библиотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, которая поддерживает Next.js 13–16 с React 18 или 19. Установите библиотеку и клиент Sanity в проект Next.js:

[inline-code-attrs-start title = 'Установка пакетов'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Отображение виджета на странице поста

Страница является серверным компонентом (Server Component). Она запрашивает пост из Sanity по slug и передаёт `_id` поста в виджет комментариев как `urlId`. Создайте файл `app/posts/[slug]/page.tsx`, используя клиент из Шага 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Если вы вошли в FastComments, приведённый выше фрагмент кода содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

В примере клиент импортируется из `sanity/client.ts` в корне проекта. Измените путь импорта в соответствии с расположением вашего файла клиента. Замените `https://example.com/posts/` на публичный URL ваших страниц постов.

- `urlId` идентифицирует ветку комментариев. В качестве значения используется `_id` поста.
- `url` — это ссылка на страницу, которую FastComments использует в уведомлениях.
- `key` заставляет React монтировать новый виджет, когда читатель переходит с одного поста на другой.
- Компонент `FastComments` сам объявляет `'use client'`, поэтому его можно рендерить из серверного компонента без обёртки.

В Next.js 14 и более ранних версиях `params` является обычным объектом, а не Promise, и `await` возвращает тот же объект.

#### Аккаунты в регионе EU

Если ваш аккаунт FastComments находится в регионе EU, добавьте `region="eu"` в компонент `FastComments`.