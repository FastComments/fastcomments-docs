Ta korak uporablja Next.js App Router in [knjižnico FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, ki podpira Next.js 13 do 16 z React 18 ali 19. Namestite knjižnico in Sanity odjemalca v projekt Next.js:

[inline-code-attrs-start title = 'Namestitev paketov'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Prikaz gradnika na strani prispevka

Stran je Server Component. Pridobi prispevek iz Sanity po slug in podaja `_id` prispevka gradniku za komentarje kot `urlId`. Ustvarite `app/posts/[slug]/page.tsx` z uporabo odjemalca iz 1. koraka:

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

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

Primer uvozi odjemalca iz `sanity/client.ts` v korenski mapi projekta. Prilagodite pot uvoza na lokacijo vaše datoteke odjemalca. Zamenjajte `https://example.com/posts/` z javnim URL-jem vaših strani prispevkov.

- `urlId` identificira nit komentarjev. Nastavljen je na `_id` prispevka.
- `url` je povezava do strani, ki jo FastComments uporablja v obvestilih.
- `key` poskrbi, da React namesti nov gradnik, ko bralec preide z enega prispevka na drugega.
- Komponenta `FastComments` sama deklarira `'use client'`, zato jo je mogoče prikazati iz Server Component brez ovijalca.

V Next.js 14 in starejših je `params` navaden objekt namesto Promise, `await` nanj pa vrne isti objekt.

#### EU računi

Če je vaš račun FastComments v regiji EU, dodajte `region="eu"` komponenti `FastComments`.