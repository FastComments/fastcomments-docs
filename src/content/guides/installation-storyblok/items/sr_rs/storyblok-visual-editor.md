Визуелни уредник учитава URL прегледа фронтенда, постављен под Settings > Visual Editor, у iframe. Storyblok захтева да преглед буде сервиран преко HTTPS. FastComments виџет ради на тој страници као на јавном сајту, тако да подлеже истој провери домена.

Постоје два начина за руковање виџетом у Визуелном уреднику.

#### Приказивање виџета у Визуелном уреднику

Додајте домен URL прегледа на [страницу за конфигурацију домена](https://fastcomments.com/auth/my-account/configure-domains) свог FastComments налога. Виџет у прегледу учитава исту дискусију као и јавна страница, јер је `urlId` UUID приче на оба места. Коментари објављени из прегледа су стварни коментари на тој дискусији.

#### Сакривање виџета у Визуелном уреднику

Визуелни уредник додаје параметре упита на URL прегледа, укључујући `_storyblok`, који садржи нумерички ID приче која се уређује. Фронтенд може проверити овај параметар и прескочити виџет. У рути из [Додавање FastComments блока за уреднике](#storyblok-fastcomments-block), изостављање `storyUuid` чини да блок не приказује ништа:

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

Читање `searchParams` чини да Next.js приказује страницу у време захтева уместо у време изградње. Ако се преглед извршава као засебан deployment, уместо тога може се проверити променљива окружења постављена само на том deployment-у, чиме јавне странице остају статичке.

Овај пример приказује само руковање коментарима. Учитавање садржаја нацрта и живих ажурирања у Визуелном уреднику покривено је у [Storyblok водичу за Next.js визуелни преглед](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).