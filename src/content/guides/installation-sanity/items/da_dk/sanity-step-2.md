Dette trin bruger Next.js App Router og [FastComments Next.js-biblioteket](/guide-lib-nextjs.html), `fastcomments-nextjs`, som understøtter Next.js 13 til 16 med React 18 eller 19. Installér biblioteket og Sanity-klienten i Next.js-projektet:

[inline-code-attrs-start title = 'Installér pakker'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Render widgetten på indlægssiden

Siden er en Server Component. Den henter indlægget fra Sanity via slug og sender indlæggets `_id` til kommentar-widgetten som `urlId`. Opret `app/posts/[slug]/page.tsx` med klienten fra Trin 1:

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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Erstat ellers `demo` med dit tenant-ID.

Eksemplet importerer klienten fra `sanity/client.ts` i projektroden. Tilpas importstien til placeringen af din klientfil. Erstat `https://example.com/posts/` med den offentlige URL for dine indlægssider.

- `urlId` identificerer kommentartråden. Den er sat til indlæggets `_id`.
- `url` er linket til siden, som FastComments bruger i notifikationer.
- `key` får React til at montere en ny widget, når læseren navigerer fra ét indlæg til et andet.
- Komponenten `FastComments` erklærer selv `'use client'`, så den kan renderes fra en Server Component uden en wrapper.

I Next.js 14 og tidligere er `params` et almindeligt objekt i stedet for et Promise, og `await` på det returnerer det samme objekt.

#### EU-konti

Hvis din FastComments-konto er i EU-regionen, skal du tilføje `region="eu"` til komponenten `FastComments`.