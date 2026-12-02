Визуальный редактор загружает URL предпросмотра фронтенда, заданный в Settings > Visual Editor, в iframe. Storyblok требует, чтобы предпросмотр обслуживался по HTTPS. Виджет FastComments работает на этой странице так же, как на публичном сайте, поэтому к нему применяется та же проверка домена.

Есть два способа работы с виджетом в Визуальном редакторе.

#### Показывать виджет в Визуальном редакторе

Добавьте домен URL предпросмотра на [страницу настройки доменов](https://fastcomments.com/auth/my-account/configure-domains) вашего аккаунта FastComments. Виджет в предпросмотре загружает ту же ветку обсуждения, что и публичная страница, поскольку `urlId` в обоих случаях — это UUID истории. Комментарии, отправленные из предпросмотра, являются реальными комментариями в этой ветке.

#### Скрывать виджет в Визуальном редакторе

Визуальный редактор добавляет параметры запроса к URL предпросмотра, включая `_storyblok`, который содержит числовой ID редактируемой истории. Фронтенд может проверять этот параметр и пропускать виджет. В маршруте из раздела [Добавление блока FastComments для редакторов](#storyblok-fastcomments-block), если не передавать `storyUuid`, блок не отрисует ничего:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Чтение `searchParams` заставляет Next.js рендерить страницу во время запроса, а не во время сборки. Если предпросмотр работает как отдельное развертывание, вместо этого можно проверять переменную окружения, заданную только в этом развертывании, что позволяет сохранить публичные страницы статическими.

В этом примере показана только обработка комментариев. Загрузка чернового контента и live-обновления в Визуальном редакторе описаны в [руководстве Storyblok по визуальному предпросмотру для Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).