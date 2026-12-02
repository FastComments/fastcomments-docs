Ovaj korak koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 s React 18 ili 19. Instalirajte biblioteku i Sanity klijent u Next.js projekt:

[inline-code-attrs-start title = 'Instalacija paketa'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Prikaz widgeta na stranici objave

Stranica je Server Component. Dohvaća objavu iz Sanityja po slugu i prosljeđuje `_id` objave widgetu za komentare kao `urlId`. Kreirajte `app/posts/[slug]/page.tsx`, koristeći klijent iz Koraka 1:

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Primjer uvozi klijent iz `sanity/client.ts` u korijenu projekta. Prilagodite putanju uvoza lokaciji vaše datoteke klijenta. Zamijenite `https://example.com/posts/` javnim URL-om vaših stranica objava.

- `urlId` identificira nit komentara. Postavlja se na `_id` objave.
- `url` je poveznica na stranicu koju FastComments koristi u obavijestima.
- `key` tjera React da montira novi widget kada čitatelj prijeđe s jedne objave na drugu.
- Komponenta `FastComments` sama deklarira `'use client'`, pa se može renderirati iz Server Componente bez omotača.

U Next.js 14 i ranijim verzijama, `params` je običan objekt umjesto Promise, a `await` na njemu vraća isti objekt.

#### EU računi

Ako je vaš FastComments račun u EU regiji, dodajte `region="eu"` komponenti `FastComments`.