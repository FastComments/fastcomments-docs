Questo esempio usa il Next.js App Router e la [libreria FastComments per Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, che supporta Next.js da 13 a 16 con React 18 o 19.

[inline-code-attrs-start title = 'Installa la libreria FastComments per Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La pagina seguente è un server component per la rotta `/blog/[slug]`. Presuppone che gli articoli del blog siano story in una cartella con slug `blog`, quindi lo slug completo di un articolo è `blog/<slug>`. Renderizza il contenuto della story con `StoryblokBlock` e poi il widget dei commenti, usando l'UUID della story come `urlId`:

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

Se sei connesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Note sull'esempio:

- Il componente `FastComments` dichiara `'use client'` al proprio interno, quindi può essere renderizzato da un server component senza un wrapper.
- Il client API di Storyblok viene eseguito solo sul server in questa pagina, quindi il token di accesso non viene inviato al browser e `STORYBLOK_DELIVERY_API_TOKEN` non ha bisogno del prefisso `NEXT_PUBLIC_`.
- La prop `key` fa sì che React monti un nuovo widget quando il lettore passa da una story a un'altra.
- `params` è una promise in Next.js 15 e versioni successive. In Next.js 13 e 14 è un oggetto semplice, e `await` su di esso restituisce lo stesso oggetto.
- Per gli account nella regione UE, aggiungi `region="eu"` al componente `FastComments`. Questa impostazione è indipendente dalla regione dello spazio Storyblok.

Il widget dei commenti usa l'URL corrente della pagina come link per le email di notifica e la pagina di moderazione. Per collegare i commenti a un URL diverso, passa una prop `url`. Vedi [Come i commenti sono collegati a pagine e articoli](/guide-customizations-and-configuration.html#url-id).

Per le applicazioni React che non usano Next.js, la [libreria React](/guide-lib-react.html) fornisce il componente `FastCommentsCommentWidget`, che accetta le stesse prop `tenantId` e `urlId`.

Per consentire agli editor di scegliere quali story hanno i commenti e dove il widget appare nella story, renderizza invece il widget da un blocco, come descritto in [Aggiungere un blocco FastComments per gli editor](#storyblok-fastcomments-block).