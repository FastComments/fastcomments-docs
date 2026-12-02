Този пример използва Next.js App Router и [FastComments Next.js библиотеката](/guide-lib-nextjs.html), `fastcomments-nextjs`, която поддържа Next.js 13 до 16 с React 18 или 19.

[inline-code-attrs-start title = 'Инсталиране на FastComments Next.js библиотеката'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страницата по-долу е сървърен компонент за маршрута `/blog/[slug]`. Тя извлича записа с функцията `getPostBySlug` от предишната стъпка и изобразява коментарния уиджет с ID на записа като `urlId`:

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

Ако сте влезли в FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Забележки за примера:

- Компонентът `FastComments` сам декларира `'use client'`, така че може да бъде изобразен от сървърен компонент без обвивка.
- Contentful клиентът работи само на сървъра в тази страница, така че токенът за достъп не се изпраща до браузъра и променливите на средата не се нуждаят от префикса `NEXT_PUBLIC_`.
- Пропърти `key` кара React да монтира нов уиджет, когато читателят навигира от един запис към друг.
- `params` е promise в Next.js 15 и по-нови версии. В Next.js 13 и 14 той е обикновен обект, а `await` върху него връща същия обект.
- За акаунти в EU региона добавете `region="eu"` към компонента.

Коментарният уиджет използва текущия URL на страницата като връзка за имейлите с известия и страницата за модерация. За да свържете коментарите с различен URL, подайте пропърти `url`. Вижте [Как коментарите се свързват със страници и статии](/guide-customizations-and-configuration.html#url-id).

За React приложения, които не използват Next.js, [React библиотеката](/guide-lib-react.html) предоставя компонента `FastCommentsCommentWidget`, който приема същите пропъртита `tenantId` и `urlId`.