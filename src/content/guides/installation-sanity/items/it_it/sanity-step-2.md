Questo passaggio utilizza il Next.js App Router e la [libreria FastComments per Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, che supporta Next.js da 13 a 16 con React 18 o 19. Installa la libreria e il client Sanity nel progetto Next.js:

[inline-code-attrs-start title = 'Installazione dei pacchetti'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Renderizzare il Widget nella Pagina del Post

La pagina è un Server Component. Interroga il post da Sanity tramite slug e passa l'`_id` del post al widget dei commenti come `urlId`. Crea `app/posts/[slug]/page.tsx`, utilizzando il client del Passaggio 1:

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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

L'esempio importa il client da `sanity/client.ts` nella radice del progetto. Adatta il percorso di importazione alla posizione del tuo file client. Sostituisci `https://example.com/posts/` con l'URL pubblico delle tue pagine dei post.

- `urlId` identifica il thread dei commenti. È impostato sull'`_id` del post.
- `url` è il link alla pagina che FastComments utilizza nelle notifiche.
- `key` fa sì che React monti un nuovo widget quando il lettore passa da un post a un altro.
- Il componente `FastComments` dichiara `'use client'` al suo interno, quindi può essere renderizzato da un Server Component senza un wrapper.

In Next.js 14 e versioni precedenti, `params` è un oggetto semplice invece di una Promise, e `await` su di esso restituisce lo stesso oggetto.

#### Account UE

Se il tuo account FastComments si trova nella regione UE, aggiungi `region="eu"` al componente `FastComments`.