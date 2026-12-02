Dit voorbeeld gebruikt de Next.js App Router en de [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 tot en met 16 met React 18 of 19 ondersteunt.

[inline-code-attrs-start title = 'Installeer de FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

De pagina hieronder is een server component voor de route `/blog/[slug]`. Er wordt vanuit gegaan dat de blogposts verhalen zijn in een map met de slug `blog`, dus de volledige slug van een post is `blog/<slug>`. Het rendert de inhoud van het verhaal met `StoryblokBlock` en daarna de comment widget, met de UUID van het verhaal als `urlId`:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Opmerkingen bij het voorbeeld:

- De `FastComments` component declareert zelf `'use client'`, dus deze kan worden gerenderd vanuit een server component zonder wrapper.
- De Storyblok API client draait op deze pagina alleen op de server, dus het access token wordt niet naar de browser gestuurd en `STORYBLOK_DELIVERY_API_TOKEN` heeft het `NEXT_PUBLIC_` prefix niet nodig.
- De `key` prop zorgt ervoor dat React een nieuwe widget mount wanneer de lezer van het ene verhaal naar het andere navigeert.
- `params` is een promise in Next.js 15 en later. In Next.js 13 en 14 is het een gewoon object, en `await` erop geeft hetzelfde object terug.
- Voor accounts in de EU-regio voeg je `region="eu"` toe aan de `FastComments` component. Deze instelling is onafhankelijk van de regio van de Storyblok space.

De comment widget gebruikt de huidige pagina-URL als link voor notificatie-e-mails en de moderatiepagina. Om reacties aan een andere URL te koppelen, geef je een `url` prop mee. Zie [How Comments are Tied to Pages and Articles](/guide-customizations-and-configuration.html#url-id).

Voor React-applicaties die Next.js niet gebruiken, biedt de [React library](/guide-lib-react.html) de `FastCommentsCommentWidget` component, die dezelfde `tenantId` en `urlId` props gebruikt.

Om redacteuren te laten kiezen welke verhalen reacties hebben en waar de widget in het verhaal verschijnt, render je de widget in plaats daarvan vanuit een block, zoals beschreven in [Add a FastComments Block for Editors](#storyblok-fastcomments-block).