Dit voorbeeld gebruikt de Next.js App Router en de [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 tot 16 met React 18 of 19 ondersteunt.

[inline-code-attrs-start title = 'Installeer de FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

De pagina hieronder is een server component voor de route `/blog/[slug]`. Het haalt de entry op met de `getPostBySlug` functie uit de vorige stap en rendert de comment widget met de entry ID als `urlId`:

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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Opmerkingen bij het voorbeeld:

- De `FastComments` component declareert zelf `'use client'`, dus deze kan worden gerenderd vanuit een server component zonder wrapper.
- De Contentful client draait op deze pagina alleen op de server, dus het access token wordt niet naar de browser gestuurd en de environment variables hebben het `NEXT_PUBLIC_` prefix niet nodig.
- De `key` prop zorgt ervoor dat React een nieuwe widget mount wanneer de lezer van de ene entry naar de andere navigeert.
- `params` is een promise in Next.js 15 en later. In Next.js 13 en 14 is het een gewoon object, en `await` erop geeft hetzelfde object terug.
- Voor accounts in de EU-regio: voeg `region="eu"` toe aan de component.

De comment widget gebruikt de huidige pagina-URL als link voor notificatie-e-mails en de moderatiepagina. Om reacties aan een andere URL te koppelen, geef een `url` prop door. Zie [How Comments are Tied to Pages and Articles](/guide-customizations-and-configuration.html#url-id).

Voor React-applicaties die Next.js niet gebruiken, biedt de [React library](/guide-lib-react.html) de `FastCommentsCommentWidget` component, die dezelfde `tenantId` en `urlId` props gebruikt.