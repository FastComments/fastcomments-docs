Ovaj korak koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 sa React 18 ili 19. Instalirajte biblioteku i Sanity klijent u Next.js projekat:

[inline-code-attrs-start title = 'Instalacija paketa'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Prikaz vidžeta na stranici posta

Stranica je Server Component. Ona dohvata post iz Sanity-ja po slug-u i prosleđuje `_id` posta vidžetu za komentare kao `urlId`. Napravite `app/posts/[slug]/page.tsx`, koristeći klijent iz Koraka 1:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Primer uvozi klijent iz `sanity/client.ts` u korenu projekta. Prilagodite putanju uvoza lokaciji vaše datoteke klijenta. Zamenite `https://example.com/posts/` javnim URL-om vaših stranica posta.

- `urlId` identifikuje nit komentara. Postavljen je na `_id` posta.
- `url` je link do stranice koji FastComments koristi u notifikacijama.
- `key` navodi React da montira novi vidžet kada čitalac pređe sa jednog posta na drugi.
- Komponenta `FastComments` sama deklariše `'use client'`, tako da se može renderovati iz Server Component bez omotača.

U Next.js 14 i ranijim verzijama, `params` je običan objekat umesto Promise, i `await` nad njim vraća isti objekat.

#### EU nalozi

Ako je vaš FastComments nalog u EU regionu, dodajte `region="eu"` komponenti `FastComments`.