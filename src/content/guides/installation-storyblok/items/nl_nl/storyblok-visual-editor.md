De Visual Editor laadt de preview-URL van de frontend, ingesteld onder Settings > Visual Editor, in een iframe. Storyblok vereist dat de preview via HTTPS wordt aangeboden. De FastComments-widget draait op die pagina net als op de publieke site, en valt dus onder dezelfde domeincontrole.

Er zijn twee manieren om de widget in de Visual Editor te behandelen.

#### De widget tonen in de Visual Editor

Voeg het domein van de preview-URL toe op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je FastComments-account. De widget in de preview laadt dezelfde thread als de publieke pagina, omdat de `urlId` op beide plekken de story-UUID is. Reacties geplaatst vanuit de preview zijn echte reacties op die thread.

#### De widget verbergen in de Visual Editor

De Visual Editor voegt queryparameters toe aan de preview-URL, waaronder `_storyblok`, die de numerieke ID bevat van de story die wordt bewerkt. De frontend kan op deze parameter controleren en de widget overslaan. In de route uit [Add a FastComments Block for Editors](#storyblok-fastcomments-block) zorgt het weglaten van `storyUuid` ervoor dat het blok niets rendert:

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

Het lezen van `searchParams` zorgt ervoor dat Next.js de pagina tijdens de request rendert in plaats van tijdens de build. Als de preview draait als een aparte deployment, kan in plaats daarvan een omgevingsvariabele worden gecontroleerd die alleen op die deployment is gezet, waardoor de publieke pagina's statisch blijven.

Dit voorbeeld toont alleen de afhandeling van reacties. Het laden van conceptinhoud en live updates in de Visual Editor worden behandeld in [Storyblok's Next.js visual preview guide](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).