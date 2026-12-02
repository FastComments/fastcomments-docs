Ovaj primjer koristi Next.js App Router i [FastComments Next.js biblioteku](/guide-lib-nextjs.html), `fastcomments-nextjs`, koja podržava Next.js 13 do 16 s React 18 ili 19.

[inline-code-attrs-start title = 'Instalirajte FastComments Next.js biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Stranica u nastavku je server komponenta za rutu `/blog/[slug]`. Dohvaća unos funkcijom `getPostBySlug` iz prethodnog koraka i prikazuje widget za komentare s ID-om unosa kao `urlId`:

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače, zamijenite `demo` svojim tenant ID-om.

Napomene o primjeru:

- Komponenta `FastComments` sama deklarira `'use client'`, pa se može prikazati iz server komponente bez omotača.
- Contentful klijent radi samo na serveru na ovoj stranici, pa se pristupni token ne šalje pregledniku i varijable okruženja ne trebaju prefiks `NEXT_PUBLIC_`.
- Prop `key` tjera React da montira novi widget kada čitatelj prijeđe s jednog unosa na drugi.
- `params` je obećanje (promise) u Next.js 15 i novijim. U Next.js 13 i 14 to je običan objekt, a `await` na njemu vraća isti objekt.
- Za račune u EU regiji dodajte `region="eu"` komponenti.

Widget za komentare koristi URL trenutne stranice kao poveznicu u e-porukama s obavijestima i na stranici za moderaciju. Da biste povezali komentare s drugim URL-om, proslijedite prop `url`. Pogledajte [Kako su komentari povezani sa stranicama i člancima](/guide-customizations-and-configuration.html#url-id).

Za React aplikacije koje ne koriste Next.js, [React biblioteka](/guide-lib-react.html) nudi komponentu `FastCommentsCommentWidget`, koja prima iste propove `tenantId` i `urlId`.