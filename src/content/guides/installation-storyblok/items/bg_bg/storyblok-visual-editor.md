Визуалният редактор зарежда preview URL адреса на фронтенда, зададен под Settings > Visual Editor, в iframe. Storyblok изисква preview-то да се сервира през HTTPS. FastComments уиджетът работи в тази страница както на публичния сайт, така че е подложен на същата проверка на домейна.

Има два начина за обработка на уиджета във Визуалния редактор.

#### Показване на уиджета във Визуалния редактор

Добавете домейна на preview URL адреса към [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains) на вашия FastComments акаунт. Уиджетът в preview-то зарежда същата нишка като публичната страница, защото `urlId` е UUID на историята и на двете места. Коментарите, публикувани от preview-то, са реални коментари в тази нишка.

#### Скриване на уиджета във Визуалния редактор

Визуалният редактор добавя query параметри към preview URL адреса, включително `_storyblok`, който съдържа числовия ID на редактираната история. Фронтендът може да провери за този параметър и да пропусне уиджета. В маршрута от [Добавяне на FastComments блок за редактори](#storyblok-fastcomments-block), пропускането на `storyUuid` кара блока да не рендерира нищо:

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

Четенето на `searchParams` кара Next.js да рендерира страницата по време на заявка вместо по време на билд. Ако preview-то работи като отделно внедряване, вместо това може да се провери променлива на средата, зададена само на това внедряване, което запазва публичните страници статични.

Този пример показва само обработката на коментарите. Зареждането на чернова съдържание и живите обновявания във Визуалния редактор са разгледани в [ръководството на Storyblok за Next.js визуален preview](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).