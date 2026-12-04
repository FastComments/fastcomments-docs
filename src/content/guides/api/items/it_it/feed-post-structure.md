Un oggetto `FeedPost` rappresenta un post in un feed di FastComments. Un feed è uno stream di post con i propri thread di commenti, renderizzato dal widget Feed. Ogni post ha un autore, contenuto avanzato opzionale, media e link, e può essere taggato in modo che un feed possa essere filtrato.

La struttura dell'oggetto `FeedPost` è la seguente:

[inline-code-attrs-start title = 'Struttura di FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. L'elenco dei post restituisce questo come id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** L'id dell'utente FastComments o SSO che ha creato il post. **/
    fromUserId?: string
    /** Compilato dall'utente quando non impostato. **/
    fromUserDisplayName?: string | null
    /** READONLY. Compilato dall'utente. **/
    fromUserAvatar?: string | null
    /** Usato per filtrare un feed. **/
    tags?: string[]
    /** Memorizzato per il tuo utilizzo. I feed sono sempre ordinati dal più recente al più vecchio. **/
    weight?: number
    /** Coppie chiave/valore libere per il tuo utilizzo. **/
    meta?: Record<string, string>
    /** HTML sanificato. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Tipo di reazione associato al conteggio. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** A dove punta l'elemento multimediale quando viene cliccato. **/
    linkUrl?: string
    /** Una voce per ogni rendition. Il widget sceglie la più adatta. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Il testo del link, come "Iscriviti ora". **/
    text?: string
    /** Un'intestazione mostrata con il link. **/
    title?: string
    /** Una descrizione mostrata con il link. **/
    description?: string
    url?: string
}
[inline-code-end]

Note:

- Alcuni di questi campi sono contrassegnati come `READONLY` - vengono restituiti dall'API ma non possono essere impostati.
- I commenti su un post sono commenti normali il cui `urlId` è `post:` seguito dall'id del post. Usa quel valore con l'API Comment per leggere o creare commenti su un post.