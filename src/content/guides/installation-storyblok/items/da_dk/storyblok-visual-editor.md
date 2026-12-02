Visual Editor indlæser frontendens preview-URL, som er angivet under Settings > Visual Editor, i en iframe. Storyblok kræver, at previewet serveres over HTTPS. FastComments-widgetten kører på den side ligesom på det offentlige site, så den er underlagt det samme domænetjek.

Der er to måder at håndtere widgetten i Visual Editor.

#### Vis widgetten i Visual Editor

Tilføj domænet for preview-URL'en til [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains) på din FastComments-konto. Widgetten i previewet indlæser samme tråd som den offentlige side, fordi `urlId` er story-UUID'en begge steder. Kommentarer, der sendes fra previewet, er rigtige kommentarer på den tråd.

#### Skjul widgetten i Visual Editor

Visual Editor tilføjer query-parametre til preview-URL'en, herunder `_storyblok`, som indeholder det numeriske ID for den story, der redigeres. Frontenden kan tjekke for denne parameter og springe widgetten over. I routen fra [Tilføj en FastComments Block for redaktører](#storyblok-fastcomments-block) gør udeladelse af `storyUuid`, at blocken ikke renderer noget:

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

Læsning af `searchParams` får Next.js til at rendere siden ved request-tid i stedet for ved build-tid. Hvis previewet kører som en separat deployment, kan man i stedet tjekke en miljøvariabel, der kun er sat på den deployment, hvilket holder de offentlige sider statiske.

Dette eksempel viser kun håndteringen af kommentarer. Indlæsning af draft-indhold og live-opdateringer i Visual Editor er dækket i [Storybloks Next.js visual preview-guide](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).