Цей крок використовує Next.js App Router та [бібліотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, яка підтримує Next.js 13–16 з React 18 або 19. Встановіть бібліотеку та клієнт Sanity у проєкті Next.js:

[inline-code-attrs-start title = 'Встановлення пакетів'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Відображення віджета на сторінці публікації

Сторінка є Server Component. Вона запитує публікацію з Sanity за slug і передає `_id` публікації у віджет коментарів як `urlId`. Створіть `app/posts/[slug]/page.tsx`, використовуючи клієнт із Кроку 1:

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

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш ID орендаря. В іншому випадку замініть `demo` на ваш ID орендаря.

Приклад імпортує клієнт із `sanity/client.ts` у корені проєкту. Скоригуйте шлях імпорту відповідно до розташування вашого файлу клієнта. Замініть `https://example.com/posts/` на публічну URL-адресу ваших сторінок публікацій.

- `urlId` ідентифікує гілку коментарів. Він встановлюється на `_id` публікації.
- `url` — це посилання на сторінку, яке FastComments використовує в сповіщеннях.
- `key` змушує React монтувати новий віджет, коли читач переходить від однієї публікації до іншої.
- Компонент `FastComments` сам оголошує `'use client'`, тому його можна відображати з Server Component без обгортки.

У Next.js 14 і раніших версіях `params` є звичайним об'єктом замість Promise, а `await` над ним повертає той самий об'єкт.

#### Облікові записи EU

Якщо ваш обліковий запис FastComments знаходиться в регіоні EU, додайте `region="eu"` до компонента `FastComments`.