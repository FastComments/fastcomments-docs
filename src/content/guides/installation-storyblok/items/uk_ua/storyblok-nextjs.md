Цей приклад використовує Next.js App Router та [бібліотеку FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, яка підтримує Next.js 13–16 з React 18 або 19.

[inline-code-attrs-start title = 'Встановлення бібліотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Сторінка нижче є серверним компонентом для маршруту `/blog/[slug]`. Вона припускає, що публікації блогу — це історії в папці зі слагом `blog`, тому повний слаг публікації — `blog/<slug>`. Вона рендерить вміст історії за допомогою `StoryblokBlock`, а потім віджет коментарів, використовуючи UUID історії як `urlId`:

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

Якщо ви увійшли в FastComments, фрагмент вище містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Примітки до прикладу:

- Компонент `FastComments` сам оголошує `'use client'`, тому його можна рендерити з серверного компонента без обгортки.
- Клієнт Storyblok API працює лише на сервері на цій сторінці, тому токен доступу не надсилається в браузер, і `STORYBLOK_DELIVERY_API_TOKEN` не потребує префікса `NEXT_PUBLIC_`.
- Проп `key` змушує React монтувати новий віджет, коли читач переходить від однієї історії до іншої.
- `params` є промісом у Next.js 15 і пізніших версіях. У Next.js 13 і 14 це звичайний об'єкт, і `await` повертає той самий об'єкт.
- Для акаунтів у регіоні ЄС додайте `region="eu"` до компонента `FastComments`. Це налаштування не залежить від регіону простору Storyblok.

Віджет коментарів використовує URL поточної сторінки як посилання в листах сповіщень і на сторінці модерації. Щоб прив'язати коментарі до іншого URL, передайте проп `url`. Дивіться [Як коментарі прив'язуються до сторінок і статей](/guide-customizations-and-configuration.html#url-id).

Для React-застосунків, які не використовують Next.js, [бібліотека React](/guide-lib-react.html) надає компонент `FastCommentsCommentWidget`, який приймає ті самі пропи `tenantId` і `urlId`.

Щоб дозволити редакторам вибирати, які історії мають коментарі та де віджет з'являється в історії, рендерте віджет із блоку, як описано в [Додавання блоку FastComments для редакторів](#storyblok-fastcomments-block).