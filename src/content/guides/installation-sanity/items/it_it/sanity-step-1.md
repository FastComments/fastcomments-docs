Ogni documento Sanity ha un `_id`, e l'ID non può essere modificato dopo la creazione del documento. Usare l'`_id` come ID del thread FastComments mantiene i commenti collegati al documento quando cambiano il suo slug, il titolo o l'URL.

Il frontend di solito carica un documento tramite il suo slug. Gli esempi in questa guida usano un tipo di documento denominato `post` con un campo `slug`. Sostituiscili con i nomi del tuo tipo di documento e campo.

Crea un client con `@sanity/client`, ad esempio in `sanity/client.ts`. Sostituisci l'ID del progetto e il dataset con i valori del tuo progetto Sanity:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Interroga il documento tramite slug e seleziona il suo `_id` con GROQ:

[inline-code-attrs-start title = 'Recupera un Post tramite Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Bozze e l'`_id` Pubblicato

Sanity memorizza una bozza non pubblicata come documento separato il cui ID è l'ID pubblicato con il prefisso `drafts.`, ad esempio `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. L'`_id` del documento pubblicato non ha prefisso. Il frontend deve usare l'`_id` pubblicato in modo che la bozza e la pagina pubblicata mostrino lo stesso thread.

- Con la versione API `2025-02-19` e successive, le query usano la prospettiva `published` per impostazione predefinita e restituiscono solo documenti pubblicati, quindi `_id` non ha prefisso.
- Con la prospettiva `drafts`, usata per le anteprime, `_id` è l'ID pubblicato e l'ID della bozza si trova in `_originalId`.
- Con la prospettiva `raw`, che è l'impostazione predefinita per le versioni API precedenti a `2025-02-19`, una query autenticata può restituire documenti in bozza insieme a quelli pubblicati. Imposta `perspective: 'published'` in `createClient`, oppure rimuovi il prefisso `drafts.` da `_id` prima di passarlo a FastComments.