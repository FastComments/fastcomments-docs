Un campo booleano sul tipo di documento consente agli editor di disattivare i commenti per singoli documenti. Il frontend legge il campo e renderizza il widget solo quando i commenti sono abilitati.

#### Aggiungere il Campo allo Schema

Aggiungi un campo `commentsEnabled` allo schema del tipo di documento nel tuo progetto Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // campi esistenti come title e slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` imposta il campo su `true` per i documenti creati in Studio dopo l'aggiunta del campo. I documenti esistenti non contengono la chiave `commentsEnabled` finché un editor non imposta il campo, e GROQ restituisce `null` per la chiave mancante.

#### Verificare il Campo nel Frontend

Aggiungi il campo alla proiezione GROQ:

[inline-code-attrs-start title = 'Query GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Nella pagina Next.js del Passo 2, renderizza il componente `FastComments` solo quando il campo non è `false`:

[inline-code-attrs-start title = 'Rendering Condizionale'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Il controllo utilizza `!== false` in modo che i documenti senza un valore per il campo mostrino comunque i commenti. Per nascondere invece i commenti sui documenti senza un valore, usa `post.commentsEnabled === true`.

Nascondere il widget non elimina i commenti esistenti del documento. Vengono mostrati di nuovo quando il campo viene riportato a `true`.