Візуальний редактор завантажує URL попереднього перегляду фронтенду, вказаний у Settings > Visual Editor, в iframe. Storyblok вимагає, щоб попередній перегляд обслуговувався через HTTPS. Віджет FastComments працює на цій сторінці так само, як і на публічному сайті, тому він підпадає під ту саму перевірку домену.

Є два способи роботи з віджетом у Візуальному редакторі.

#### Показувати віджет у Візуальному редакторі

Додайте домен URL попереднього перегляду на [сторінку налаштування доменів](https://fastcomments.com/auth/my-account/configure-domains) вашого облікового запису FastComments. Віджет у попередньому перегляді завантажує той самий тред, що й публічна сторінка, оскільки `urlId` — це UUID історії в обох випадках. Коментарі, опубліковані з попереднього перегляду, є справжніми коментарями цього треду.

#### Приховати віджет у Візуальному редакторі

Візуальний редактор додає параметри запиту до URL попереднього перегляду, включно з `_storyblok`, який містить числовий ID історії, що редагується. Фронтенд може перевіряти цей параметр і пропускати віджет. У маршруті з [Додавання блоку FastComments для редакторів](#storyblok-fastcomments-block), якщо не передавати `storyUuid`, блок не відрендерить нічого:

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

Читання `searchParams` змушує Next.js рендерити сторінку під час запиту замість під час збірки. Якщо попередній перегляд працює як окреме розгортання, замість цього можна перевіряти змінну середовища, встановлену лише на цьому розгортанні, що дозволяє зберегти публічні сторінки статичними.

Цей приклад показує лише обробку коментарів. Завантаження чернеткового вмісту та живі оновлення у Візуальному редакторі розглядаються в [посібнику Storyblok з візуального попереднього перегляду для Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).