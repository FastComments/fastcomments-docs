Questo esempio usa il Next.js App Router e la [libreria FastComments per Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, che supporta Next.js da 13 a 16 con React 18 o 19.

[inline-code-attrs-start title = 'Installa la libreria FastComments per Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

La pagina seguente è un server component per la rotta `/blog/[slug]`. Recupera l'articolo con la funzione `getPostBySlug` del passaggio precedente e renderizza il widget dei commenti con l'ID dell'articolo come `urlId`:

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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Note sull'esempio:

- Il componente `FastComments` dichiara `'use client'` al suo interno, quindi può essere renderizzato da un server component senza un wrapper.
- Il client Contentful viene eseguito solo sul server in questa pagina, quindi il token di accesso non viene inviato al browser e le variabili d'ambiente non necessitano del prefisso `NEXT_PUBLIC_`.
- La prop `key` fa sì che React monti un nuovo widget quando il lettore passa da un articolo a un altro.
- `params` è una promise in Next.js 15 e versioni successive. In Next.js 13 e 14 è un oggetto semplice, e `await` su di esso restituisce lo stesso oggetto.
- Per gli account nella regione UE, aggiungi `region="eu"` al componente.

Il widget dei commenti usa l'URL della pagina corrente come link per le email di notifica e la pagina di moderazione. Per collegare i commenti a un URL diverso, passa una prop `url`. Vedi [Come i commenti sono collegati a pagine e articoli](/guide-customizations-and-configuration.html#url-id).

Per le applicazioni React che non usano Next.js, la [libreria React](/guide-lib-react.html) fornisce il componente `FastCommentsCommentWidget`, che accetta le stesse prop `tenantId` e `urlId`.