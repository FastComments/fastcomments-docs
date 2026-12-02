Тази стъпка използва Next.js App Router и [FastComments Next.js библиотеката](/guide-lib-nextjs.html), `fastcomments-nextjs`, която поддържа Next.js 13 до 16 с React 18 или 19. Инсталирайте библиотеката и Sanity клиента в Next.js проекта:

[inline-code-attrs-start title = 'Инсталиране на пакетите'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Рендиране на уиджета на страницата на публикацията

Страницата е Server Component. Тя извлича публикацията от Sanity по slug и предава `_id` на публикацията към уиджета за коментари като `urlId`. Създайте `app/posts/[slug]/page.tsx`, като използвате клиента от Стъпка 1:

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

Ако сте влезли във FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Примерът импортира клиента от `sanity/client.ts` в основната директория на проекта. Коригирайте пътя на импортиране според местоположението на вашия клиентски файл. Заменете `https://example.com/posts/` с публичния URL на страниците с вашите публикации.

- `urlId` идентифицира нишката с коментари. Тя е зададена на `_id` на публикацията.
- `url` е линкът към страницата, който FastComments използва в известията.
- `key` кара React да монтира нов уиджет, когато читателят премине от една публикация към друга.
- Компонентът `FastComments` сам декларира `'use client'`, така че може да бъде рендиран от Server Component без обвивка.

В Next.js 14 и по-стари версии `params` е обикновен обект вместо Promise, а `await` върху него връща същия обект.

#### EU акаунти

Ако вашият FastComments акаунт е в EU региона, добавете `region="eu"` към компонента `FastComments`.