Dette eksempel bruger Next.js App Router og [FastComments Next.js-biblioteket](/guide-lib-nextjs.html), `fastcomments-nextjs`, som understøtter Next.js 13 til 16 med React 18 eller 19.

[inline-code-attrs-start title = 'Installer FastComments Next.js-biblioteket'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Siden nedenfor er en serverkomponent for ruten `/blog/[slug]`. Den henter indlægget med `getPostBySlug`-funktionen fra forrige trin og renderer kommentar-widgetten med indlæggets ID som `urlId`:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

Bemærkninger til eksemplet:

- `FastComments`-komponenten erklærer selv `'use client'`, så den kan renderes fra en serverkomponent uden en wrapper.
- Contentful-klienten kører kun på serveren på denne side, så adgangstokenet sendes ikke til browseren, og miljøvariablerne behøver ikke præfikset `NEXT_PUBLIC_`.
- `key`-prop'en får React til at montere en ny widget, når læseren navigerer fra ét indlæg til et andet.
- `params` er et promise i Next.js 15 og nyere. I Next.js 13 og 14 er det et almindeligt objekt, og `await` på det returnerer det samme objekt.
- For konti i EU-regionen skal du tilføje `region="eu"` til komponenten.

Kommentar-widgetten bruger den aktuelle side-URL som link til notifikations-e-mails og moderationssiden. For at koble kommentarer til en anden URL skal du sende en `url`-prop. Se [Hvordan kommentarer knyttes til sider og artikler](/guide-customizations-and-configuration.html#url-id).

Til React-applikationer, der ikke bruger Next.js, tilbyder [React-biblioteket](/guide-lib-react.html) komponenten `FastCommentsCommentWidget`, som tager de samme `tenantId`- og `urlId`-props.