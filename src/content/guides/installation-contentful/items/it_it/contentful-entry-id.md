Ogni entry di Contentful ha un ID univoco nella sua proprietà `sys.id`. Le proprietà `sys` di Contentful non possono essere modificate, quindi l'ID rimane lo stesso quando un editor cambia lo slug, il titolo o qualsiasi altro campo dell'entry. Passare `sys.id` a FastComments come `urlId` mantiene il thread di commenti dell'entry collegato all'entry quando lo slug o la struttura degli URL del sito cambiano.

Gli esempi in questa guida utilizzano la libreria JavaScript di Contentful, `contentful`, che funziona in Node.js e nel browser:

[inline-code-attrs-start title = 'Installa la libreria Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Il seguente modulo crea un client della Content Delivery API e cerca un entry di post del blog tramite il suo slug. Presuppone un content type con ID `blogPost` che ha un campo `slug`. Lo space ID e il token di accesso della Content Delivery API vengono letti dalle variabili d'ambiente.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` restituisce una collezione il cui array `items` contiene le entry corrispondenti. Ogni entry ha un oggetto `sys`, che contiene l'ID, e un oggetto `fields` con i valori dei campi del content type. Per l'entry restituita sopra, l'ID del thread di commenti è `entry.sys.id`, ad esempio `5PeGS2SoZGSa4GuiQsigQu`.

Requisiti della Content Delivery API che si applicano a questa query:

- `content_type` è richiesto ogni volta che la query filtra su `fields`.
- Il filtro di uguaglianza `'fields.slug': slug` non funziona sui campi di testo lungo (tipo API `Text`). Il campo slug deve essere un campo di testo breve (tipo API `Symbol`).