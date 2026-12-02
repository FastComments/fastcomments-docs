Ovaj primjer koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 s React 18 ili 19.

[inline-code-attrs-start title = 'Instalirajte FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Stranica u nastavku je server komponenta za rutu `/blog/[slug]`. Pretpostavlja da su blog objave priče u mapi sa slugom `blog`, tako da je puni slug objave `blog/<slug>`. Prikazuje sadržaj priče pomoću `StoryblokBlock`, a zatim widget za komentare, s UUID-om priče kao `urlId`:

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače, zamijenite `demo` svojim tenant ID-om.

Napomene o primjeru:

- Komponenta `FastComments` sama deklarira `'use client'`, pa se može renderirati iz server komponente bez omotača.
- Storyblok API klijent radi samo na serveru na ovoj stranici, pa se pristupni token ne šalje pregledniku i `STORYBLOK_DELIVERY_API_TOKEN` ne treba prefiks `NEXT_PUBLIC_`.
- Prop `key` tjera React da montira novi widget kada čitatelj prijeđe s jedne priče na drugu.
- `params` je obećanje (promise) u Next.js 15 i novijim verzijama. U Next.js 13 i 14 to je običan objekt, a `await` nad njim vraća isti objekt.
- Za račune u EU regiji dodajte `region="eu"` komponenti `FastComments`. Ova postavka je neovisna o regiji Storyblok prostora.

Widget za komentare koristi trenutni URL stranice kao poveznicu u e-pošti s obavijestima i na stranici za moderaciju. Da biste komentare povezali s drugim URL-om, proslijedite prop `url`. Pogledajte [Kako su komentari povezani sa stranicama i člancima](/guide-customizations-and-configuration.html#url-id).

Za React aplikacije koje ne koriste Next.js, [React biblioteka](/guide-lib-react.html) nudi komponentu `FastCommentsCommentWidget`, koja prima iste propove `tenantId` i `urlId`.

Da biste urednicima omogućili odabir kojim pričama komentari pripadaju i gdje se widget pojavljuje u priči, renderirajte widget iz bloka, kako je opisano u [Dodavanje FastComments bloka za urednike](#storyblok-fastcomments-block).