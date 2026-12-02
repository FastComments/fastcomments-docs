Ta primer uporablja Next.js App Router in [knjižnico FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, ki podpira Next.js 13 do 16 z React 18 ali 19.

[inline-code-attrs-start title = 'Namestitev knjižnice FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Spodnja stran je strežniška komponenta za pot `/blog/[slug]`. Predpostavlja, da so blog prispevki zgodbe v mapi s slugom `blog`, zato je polni slug prispevka `blog/<slug>`. Vsebino zgodbe izpiše z `StoryblokBlock`, nato pa še pripomoček za komentarje, pri čemer je UUID zgodbe uporabljen kot `urlId`:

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

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš ID najemnika (tenant ID). Sicer zamenjajte `demo` z vašim ID-jem najemnika.

Opombe k primeru:

- Komponenta `FastComments` sama deklarira `'use client'`, zato jo lahko izpišete iz strežniške komponente brez ovijalnika.
- Odjemalec API-ja Storyblok se na tej strani izvaja samo na strežniku, zato žeton za dostop ni poslan v brskalnik in `STORYBLOK_DELIVERY_API_TOKEN` ne potrebuje predpone `NEXT_PUBLIC_`.
- Lastnost `key` povzroči, da React namesti nov pripomoček, ko bralec preide z ene zgodbe na drugo.
- `params` je v Next.js 15 in novejših obljuba (promise). V Next.js 13 in 14 je navaden objekt, `await` pa vrne isti objekt.
- Za račune v regiji EU dodajte `region="eu"` komponenti `FastComments`. Ta nastavitev je neodvisna od regije prostora Storyblok.

Pripomoček za komentarje kot povezavo za e-poštna obvestila in stran za moderiranje uporablja trenutni URL strani. Če želite komentarje povezati z drugim URL-jem, podajte lastnost `url`. Glejte [Kako so komentarji povezani s stranmi in članki](/guide-customizations-and-configuration.html#url-id).

Za aplikacije React, ki ne uporabljajo Next.js, [knjižnica React](/guide-lib-react.html) ponuja komponento `FastCommentsCommentWidget`, ki sprejme isti lastnosti `tenantId` in `urlId`.

Če želite urednikom omogočiti izbiro, katere zgodbe imajo komentarje in kje se pripomoček prikaže v zgodbi, izpišite pripomoček namesto tega iz bloka, kot je opisano v [Dodajanje bloka FastComments za urednike](#storyblok-fastcomments-block).