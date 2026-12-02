В этом примере используется Next.js App Router и [библиотека FastComments для Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, которая поддерживает Next.js 13–16 с React 18 или 19.

[inline-code-attrs-start title = 'Установка библиотеки FastComments для Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Страница ниже — это серверный компонент для маршрута `/blog/[slug]`. Предполагается, что посты блога — это истории в папке со слагом `blog`, поэтому полный слаг поста — `blog/<slug>`. Она рендерит содержимое истории с помощью `StoryblokBlock`, а затем виджет комментариев, используя UUID истории в качестве `urlId`:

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

Если вы вошли в FastComments, приведенный выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Примечания к примеру:

- Компонент `FastComments` сам объявляет `'use client'`, поэтому его можно рендерить из серверного компонента без обертки.
- Клиент Storyblok API на этой странице работает только на сервере, поэтому токен доступа не отправляется в браузер, и `STORYBLOK_DELIVERY_API_TOKEN` не требует префикса `NEXT_PUBLIC_`.
- Проп `key` заставляет React монтировать новый виджет, когда читатель переходит от одной истории к другой.
- `params` — это промис в Next.js 15 и новее. В Next.js 13 и 14 это обычный объект, и `await` возвращает тот же объект.
- Для аккаунтов в регионе EU добавьте `region="eu"` к компоненту `FastComments`. Эта настройка не зависит от региона пространства Storyblok.

Виджет комментариев использует текущий URL страницы в качестве ссылки в письмах с уведомлениями и на странице модерации. Чтобы привязать комментарии к другому URL, передайте проп `url`. См. [Как комментарии привязываются к страницам и статьям](/guide-customizations-and-configuration.html#url-id).

Для React-приложений, не использующих Next.js, [библиотека React](/guide-lib-react.html) предоставляет компонент `FastCommentsCommentWidget`, который принимает те же пропсы `tenantId` и `urlId`.

Чтобы редакторы могли выбирать, какие истории имеют комментарии и где виджет появляется в истории, рендерьте виджет из блока, как описано в разделе [Добавление блока FastComments для редакторов](#storyblok-fastcomments-block).