Ta primer uporablja Next.js App Router in [knjižnico FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, ki podpira Next.js 13 do 16 z React 18 ali 19.

[inline-code-attrs-start title = 'Namestitev knjižnice FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Spodnja stran je strežniška komponenta za pot `/blog/[slug]`. Pridobi vnos s funkcijo `getPostBySlug` iz prejšnjega koraka in upodobi pripomoček za komentarje z ID-jem vnosa kot `urlId`:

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

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z ID-jem vašega najemnika.

Opombe k primeru:

- Komponenta `FastComments` sama deklarira `'use client'`, zato jo lahko upodobimo iz strežniške komponente brez ovijalca.
- Odjemalec Contentful se na tej strani izvaja samo na strežniku, zato žeton za dostop ni poslan v brskalnik in okoljske spremenljivke ne potrebujejo predpone `NEXT_PUBLIC_`.
- Lastnost `key` povzroči, da React namesti nov pripomoček, ko bralec preide z enega vnosa na drugega.
- `params` je v Next.js 15 in kasneje obljuba (promise). V Next.js 13 in 14 je navaden objekt, `await` pa vrne isti objekt.
- Za račune v regiji EU dodajte komponenti `region="eu"`.

Pripomoček za komentarje kot povezavo za e-poštna obvestila in stran za moderacijo uporablja trenutni URL strani. Če želite komentarje povezati z drugim URL-jem, posredujte lastnost `url`. Glejte [Kako so komentarji povezani s strani in članki](/guide-customizations-and-configuration.html#url-id).

Za aplikacije React, ki ne uporabljajo Next.js, [knjižnica React](/guide-lib-react.html) ponuja komponento `FastCommentsCommentWidget`, ki sprejme enaki lastnosti `tenantId` in `urlId`.