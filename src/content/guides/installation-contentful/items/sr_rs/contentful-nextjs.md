Овај пример користи Next.js App Router и [FastComments Next.js библиотеку](/guide-lib-nextjs.html), `fastcomments-nextjs`, која подржава Next.js 13 до 16 са React 18 или 19.

[inline-code-attrs-start title = 'Инсталирајте FastComments Next.js библиотеку'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страница испод је серверска компонента за руту `/blog/[slug]`. Она довлачи унос помоћу функције `getPostBySlug` из претходног корака и приказује виџет за коментаре са ID-јем уноса као `urlId`:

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш tenant ID. У супротном, замените `demo` вашим tenant ID-јем.

Напомене о примеру:

- Компонента `FastComments` сама декларише `'use client'`, тако да се може приказати из серверске компоненте без омотача.
- Contentful клијент се на овој страници извршава само на серверу, тако да приступни токен није слање прегледачу и променљиве окружења не морају да имају префикс `NEXT_PUBLIC_`.
- Својство `key` наводи React да монтира нови виџет када читалац пређе са једног уноса на други.
- `params` је обећање (promise) у Next.js 15 и каснијим верзијама. У Next.js 13 и 14 то је обичан објекат, а `await` над њим враћа исти објекат.
- За налоге у EU региону, додајте `region="eu"` компоненти.

Виџет за коментаре користи тренутни URL странице као линк у е-пошама за обавештења и на страници за модерирање. Да бисте повезали коментаре са другим URL-ом, проследите својство `url`. Погледајте [Како су коментари везани за странице и чланке](/guide-customizations-and-configuration.html#url-id).

За React апликације које не користе Next.js, [React библиотека](/guide-lib-react.html) пружа компоненту `FastCommentsCommentWidget`, која прихвата иста својства `tenantId` и `urlId`.