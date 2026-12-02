Ovaj primer koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 sa React 18 ili 19.

[inline-code-attrs-start title = 'Instaliraj FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Stranica ispod je server komponenta za rutu `/blog/[slug]`. Ona dohvata unos funkcijom `getPostBySlug` iz prethodnog koraka i renderuje widget za komentare sa ID-jem unosa kao `urlId`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-jem.

Napomene o primeru:

- Komponenta `FastComments` sama deklariše `'use client'`, tako da se može renderovati iz server komponente bez omotača.
- Contentful klijent se izvršava samo na serveru na ovoj stranici, tako da se pristupni token ne šalje u pregledač i promenljive okruženja ne moraju da imaju prefiks `NEXT_PUBLIC_`.
- Prop `key` navodi React da montira novi widget kada čitalac pređe sa jednog unosa na drugi.
- `params` je obećanje (promise) u Next.js 15 i novijim verzijama. U Next.js 13 i 14 to je običan objekat, i `await` nad njim vraća isti objekat.
- Za naloge u EU regionu, dodajte `region="eu"` komponenti.

Widget za komentare koristi trenutni URL stranice kao link u e-porukama sa obaveštenjima i na stranici za moderaciju. Da biste povezali komentare sa drugim URL-om, prosledite prop `url`. Pogledajte [Kako su komentari povezani sa stranicama i člancima](/guide-customizations-and-configuration.html#url-id).

Za React aplikacije koje ne koriste Next.js, [React biblioteka](/guide-lib-react.html) pruža komponentu `FastCommentsCommentWidget`, koja prima iste propove `tenantId` i `urlId`.