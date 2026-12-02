Per consentire agli editori di attivare o disattivare i commenti per singole voci, aggiungi un campo Booleano al content type e controllalo nel frontend prima di renderizzare il widget.

#### Aggiungi il Campo al Modello di Contenuto

1. Nella web app di Contentful, vai alla scheda Content model e apri il content type, ad esempio Blog Post.
2. Clicca su Add field e seleziona Boolean.
3. Inserisci `Comments Enabled` come nome e verifica che l'ID del campo sia `commentsEnabled`.
4. Clicca su Add and configure. Facoltativamente, imposta un valore predefinito nella scheda Default value. Contentful applica i valori predefiniti alle voci quando vengono create.
5. Clicca su Confirm, poi clicca su Save per salvare il content type.

#### Controlla il Campo nel Frontend

La seguente versione della pagina Next.js renderizza il widget a meno che il campo `commentsEnabled` della voce non sia `false`. Le voci create prima che il campo esistesse, e che non hanno un valore per esso, mostrano i commenti.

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

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Per mostrare i commenti solo sulle voci in cui un editore ha impostato il campo su `true`, usa `post.fields.commentsEnabled === true` al suo posto.

Nascondere il widget non elimina i commenti della voce. Quando il campo viene ripristinato, la discussione esistente viene mostrata di nuovo perché è ancora archiviata sotto l'ID della voce.

Per consentire la lettura dei commenti esistenti impedendo quelli nuovi, mantieni il widget e passa `readonly={true}` al componente invece di nasconderlo. Vedi [Impedire Nuove Risposte e Disabilitare i Voti](/guide-customizations-and-configuration.html#readonly).