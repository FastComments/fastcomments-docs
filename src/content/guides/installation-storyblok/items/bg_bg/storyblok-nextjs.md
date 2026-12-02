Този пример използва Next.js App Router и [библиотеката FastComments за Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, която поддържа Next.js 13 до 16 с React 18 или 19.

[inline-code-attrs-start title = 'Инсталиране на библиотеката FastComments за Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страницата по-долу е сървърен компонент за маршрута `/blog/[slug]`. Тя предполага, че публикациите в блога са истории в папка със слъг `blog`, така че пълният слъг на публикация е `blog/<slug>`. Тя изобразява съдържанието на историята с `StoryblokBlock`, а след това уиджета за коментари, като UUID на историята се използва като `urlId`:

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

Ако сте влезли в FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Бележки към примера:

- Компонентът `FastComments` сам декларира `'use client'`, така че може да бъде изобразен от сървърен компонент без обвивка.
- API клиентът на Storyblok се изпълнява само на сървъра в тази страница, така че токенът за достъп не се изпраща до браузъра и `STORYBLOK_DELIVERY_API_TOKEN` не се нуждае от префикса `NEXT_PUBLIC_`.
- Пропърти `key` кара React да монтира нов уиджет, когато читателят премине от една история към друга.
- `params` е promise в Next.js 15 и по-нови версии. В Next.js 13 и 14 той е обикновен обект, а `await` върху него връща същия обект.
- За акаунти в региона на ЕС добавете `region="eu"` към компонента `FastComments`. Тази настройка е независима от региона на Storyblok пространството.

Уиджетът за коментари използва текущия URL на страницата като линк за имейлите с известия и страницата за модериране. За да свържете коментарите с различен URL, подайте пропърти `url`. Вижте [Как коментарите се свързват със страници и статии](/guide-customizations-and-configuration.html#url-id).

За React приложения, които не използват Next.js, [библиотеката за React](/guide-lib-react.html) предоставя компонента `FastCommentsCommentWidget`, който приема същите пропъртита `tenantId` и `urlId`.

За да позволите на редакторите да избират кои истории имат коментари и къде се появява уиджетът в историята, изобразете уиджета от блок вместо това, както е описано в [Добавяне на блок FastComments за редактори](#storyblok-fastcomments-block).