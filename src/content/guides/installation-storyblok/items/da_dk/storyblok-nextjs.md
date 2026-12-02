Dette eksempel bruger Next.js App Router og [FastComments Next.js-biblioteket](/guide-lib-nextjs.html), `fastcomments-nextjs`, som understøtter Next.js 13 til 16 med React 18 eller 19.

[inline-code-attrs-start title = 'Installer FastComments Next.js-biblioteket'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Siden nedenfor er en serverkomponent for ruten `/blog/[slug]`. Den antager, at blogindlæg er stories i en mappe med slug'en `blog`, så den fulde slug for et indlæg er `blog/<slug>`. Den renderer story-indholdet med `StoryblokBlock` og derefter kommentar-widgetten, med story'ens UUID som `urlId`:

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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor din tenant-ID. Ellers skal du erstatte `demo` med din tenant-ID.

Bemærkninger til eksemplet:

- `FastComments`-komponenten erklærer selv `'use client'`, så den kan renderes fra en serverkomponent uden en wrapper.
- Storyblok API-klienten kører kun på serveren på denne side, så adgangstoken sendes ikke til browseren, og `STORYBLOK_DELIVERY_API_TOKEN` behøver ikke præfikset `NEXT_PUBLIC_`.
- `key`-prop'en får React til at montere en ny widget, når læseren navigerer fra én story til en anden.
- `params` er et promise i Next.js 15 og nyere. I Next.js 13 og 14 er det et almindeligt objekt, og `await` på det returnerer det samme objekt.
- For konti i EU-regionen skal du tilføje `region="eu"` til `FastComments`-komponenten. Denne indstilling er uafhængig af regionen for Storyblok-space'et.

Kommentar-widgetten bruger den aktuelle side-URL som link i notifikations-e-mails og på moderationssiden. For at koble kommentarer til en anden URL skal du sende en `url`-prop. Se [Hvordan kommentarer knyttes til sider og artikler](/guide-customizations-and-configuration.html#url-id).

For React-applikationer, der ikke bruger Next.js, tilbyder [React-biblioteket](/guide-lib-react.html) komponenten `FastCommentsCommentWidget`, som tager de samme `tenantId`- og `urlId`-props.

For at lade redaktører vælge, hvilke stories der har kommentarer, og hvor widgetten vises i story'en, skal du i stedet render widgetten fra en block, som beskrevet i [Tilføj en FastComments-block til redaktører](#storyblok-fastcomments-block).