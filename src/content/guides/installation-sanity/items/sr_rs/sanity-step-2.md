Овај корак користи Next.js App Router и [FastComments Next.js библиотеку](/guide-lib-nextjs.html), `fastcomments-nextjs`, која подржава Next.js 13 до 16 са React 18 или 19. Инсталирајте библиотеку и Sanity клијент у Next.js пројекат:

[inline-code-attrs-start title = 'Инсталација пакета'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Приказ виџета на страници чланка

Страница је Server Component. Она дохвата чланак из Sanity-ја по slug-у и прослеђује `_id` чланка виџету за коментаре као `urlId`. Направите `app/posts/[slug]/page.tsx`, користећи клијент из Корака 1:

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш tenant ID. У супротном, замените `demo` вашим tenant ID-јем.

Пример увози клијент из `sanity/client.ts` у корену пројекта. Прилагодите путању увоза локацији ваше датотеке клијента. Замените `https://example.com/posts/` јавним URL-ом ваших страница чланака.

- `urlId` идентификује нит коментара. Постављен је на `_id` чланка.
- `url` је веза ка страници коју FastComments користи у обавештењима.
- `key` тера React да монтира нови виџет када читалац прелази са једног чланка на други.
- Компонента `FastComments` сама декларише `'use client'`, тако да се може приказати из Server Component-а без омотача.

У Next.js 14 и старијим верзијама, `params` је обичан објекат уместо Promise-а, а `await` над њим враћа исти објекат.

#### EU налоги

Ако је ваш FastComments налог у EU региону, додајте `region="eu"` компоненти `FastComments`.