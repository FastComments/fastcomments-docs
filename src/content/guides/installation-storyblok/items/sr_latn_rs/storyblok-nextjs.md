Ovaj primer koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 sa React 18 ili 19.

[inline-code-attrs-start title = 'Instaliraj FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Stranica ispod je server komponenta za rutu `/blog/[slug]`. Pretpostavlja da su blog objave priče u fascikli sa slugom `blog`, tako da je puni slug objave `blog/<slug>`. Prikazuje sadržaj priče pomoću `StoryblokBlock`, a zatim widget za komentare, sa UUID priče kao `urlId`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Napomene o primeru:

- Komponenta `FastComments` sama deklariše `'use client'`, tako da se može renderovati iz server komponente bez omotača.
- Storyblok API klijent radi samo na serveru na ovoj stranici, tako da se pristupni token ne šalje u pregledač i `STORYBLOK_DELIVERY_API_TOKEN` ne mora da ima prefiks `NEXT_PUBLIC_`.
- Prop `key` navodi React da montira novi widget kada čitalac prelazi sa jedne priče na drugu.
- `params` je obećanje (promise) u Next.js 15 i novijim verzijama. U Next.js 13 i 14 to je običan objekat, i `await` na njemu vraća isti objekat.
- Za naloge u EU regionu, dodajte `region="eu"` komponenti `FastComments`. Ovo podešavanje je nezavisno od regiona Storyblok prostora.

Widget za komentare koristi trenutni URL stranice kao link u e-porukama sa obaveštenjima i na stranici za moderaciju. Da biste povezali komentare sa drugim URL-om, prosledite prop `url`. Pogledajte [Kako su komentari povezani sa stranicama i člancima](/guide-customizations-and-configuration.html#url-id).

Za React aplikacije koje ne koriste Next.js, [React biblioteka](/guide-lib-react.html) pruža komponentu `FastCommentsCommentWidget`, koja prima iste propove `tenantId` i `urlId`.

Da biste urednicima omogućili da biraju koje priče imaju komentare i gde se widget pojavljuje u priči, renderujte widget iz bloka, kako je opisano u [Dodaj FastComments blok za urednike](#storyblok-fastcomments-block).