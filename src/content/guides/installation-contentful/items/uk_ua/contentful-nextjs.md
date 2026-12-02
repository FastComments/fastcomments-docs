Цей приклад використовує Next.js App Router та [бібліотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, яка підтримує Next.js 13–16 з React 18 або 19.

[inline-code-attrs-start title = 'Встановлення бібліотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Сторінка нижче є серверним компонентом для маршруту `/blog/[slug]`. Вона отримує запис за допомогою функції `getPostBySlug` з попереднього кроку та рендерить віджет коментарів з ідентифікатором запису як `urlId`:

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

Якщо ви увійшли в FastComments, наведений вище фрагмент містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Примітки до прикладу:

- Компонент `FastComments` сам оголошує `'use client'`, тому його можна рендерити з серверного компонента без обгортки.
- Клієнт Contentful працює лише на сервері на цій сторінці, тому токен доступу не надсилається в браузер, а змінні оточення не потребують префікса `NEXT_PUBLIC_`.
- Проп `key` змушує React монтувати новий віджет, коли читач переходить від одного запису до іншого.
- `params` є промісом у Next.js 15 і пізніших версіях. У Next.js 13 та 14 це звичайний об'єкт, і `await` повертає той самий об'єкт.
- Для акаунтів у регіоні ЄС додайте `region="eu"` до компонента.

Віджет коментарів використовує URL поточної сторінки як посилання в листах сповіщень і на сторінці модерації. Щоб прив'язати коментарі до іншого URL, передайте проп `url`. Дивіться [Як коментарі прив'язуються до сторінок і статей](/guide-customizations-and-configuration.html#url-id).

Для React-застосунків, які не використовують Next.js, [бібліотека React](/guide-lib-react.html) надає компонент `FastCommentsCommentWidget`, який приймає ті самі пропи `tenantId` та `urlId`.