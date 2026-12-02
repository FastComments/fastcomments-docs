Deze stap gebruikt de Next.js App Router en de [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 tot 16 met React 18 of 19 ondersteunt. Installeer de library en de Sanity client in het Next.js project:

[inline-code-attrs-start title = 'Pakketten installeren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### De widget renderen op de postpagina

De pagina is een Server Component. Het haalt de post op uit Sanity via de slug en geeft de `_id` van de post door aan de comment-widget als `urlId`. Maak `app/posts/[slug]/page.tsx` aan, met de client uit Stap 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Het voorbeeld importeert de client uit `sanity/client.ts` in de projectroot. Pas het importpad aan naar de locatie van je clientbestand. Vervang `https://example.com/posts/` door de publieke URL van je postpagina's.

- `urlId` identificeert de comment-thread. Deze is ingesteld op de `_id` van de post.
- `url` is de link naar de pagina die FastComments gebruikt in notificaties.
- `key` zorgt ervoor dat React een nieuwe widget mount wanneer de lezer van de ene post naar de andere navigeert.
- De `FastComments` component declareert zelf `'use client'`, dus deze kan worden gerenderd vanuit een Server Component zonder wrapper.

In Next.js 14 en eerder is `params` een gewoon object in plaats van een Promise, en `await` geeft hetzelfde object terug.

#### EU-accounts

Als je FastComments-account in de EU-regio staat, voeg dan `region="eu"` toe aan de `FastComments` component.