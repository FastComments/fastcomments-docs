Овај пример користи Next.js App Router и [FastComments Next.js библиотеку](/guide-lib-nextjs.html), `fastcomments-nextjs`, која подржава Next.js 13 до 16 са React 18 или 19.

[inline-code-attrs-start title = 'Инсталирајте FastComments Next.js библиотеку'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страница испод је серверска компонента за руту `/blog/[slug]`. Претпоставља да су блог постови приче у фасцикли са слагом `blog`, тако да је пун слаг поста `blog/<slug>`. Приказује садржај приче помоћу `StoryblokBlock`, а затим виџет за коментаре, са UUID-ом приче као `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` својим ID-ом станара.

Напомене о примеру:

- Компонента `FastComments` сама декларише `'use client'`, тако да се може приказати из серверске компоненте без омотача.
- Storyblok API клијент ради само на серверу на овој страници, тако да приступни токен није послат у прегледач и `STORYBLOK_DELIVERY_API_TOKEN` не треба префикс `NEXT_PUBLIC_`.
- Својство `key` натера React да монтира нови виџет када читалац пређе са једне приче на другу.
- `params` је обећање (promise) у Next.js 15 и каснијим верзијама. У Next.js 13 и 14 то је обичан објекат, а `await` над њим враћа исти објекат.
- За налоге у EU региону, додајте `region="eu"` компоненти `FastComments`. Ово подешавање је независно од региона Storyblok простора.

Виџет за коментаре користи тренутни URL странице као линк за имејл нотификације и страницу за модерацију. Да бисте повезали коментаре са другим URL-ом, проследите својство `url`. Погледајте [Како су коментари повезани са страницама и чланцима](/guide-customizations-and-configuration.html#url-id).

За React апликације које не користе Next.js, [React библиотека](/guide-lib-react.html) пружа компоненту `FastCommentsCommentWidget`, која прихвата иста својства `tenantId` и `urlId`.

Да бисте уредницима омогућили да бирају које приче имају коментаре и где се виџет појављује у причи, прикажите виџет из блока, као што је описано у [Додајте FastComments блок за уреднике](#storyblok-fastcomments-block).