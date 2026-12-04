Een `FeedPost`-object vertegenwoordigt een bericht in een FastComments-feed. Een feed is een stroom van berichten met hun eigen commentaardraden, gerenderd door de Feed-widget. Elk bericht heeft een auteur, optionele rich content, media en links, en kan worden getagd zodat een feed kan worden gefilterd.

De structuur van het `FeedPost`-object is als volgt:

[inline-code-attrs-start title = 'FeedPost Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Het weergeven van berichten retourneert dit als id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** De id van de FastComments- of SSO-gebruiker die het bericht heeft geplaatst. **/
    fromUserId?: string
    /** Wordt gevuld vanuit de gebruiker indien niet ingesteld. **/
    fromUserDisplayName?: string | null
    /** READONLY. Wordt gevuld vanuit de gebruiker. **/
    fromUserAvatar?: string | null
    /** Wordt gebruikt om een feed te filteren. **/
    tags?: string[]
    /** Opgeslagen voor eigen gebruik. Feeds worden altijd gesorteerd van nieuw naar oud. **/
    weight?: number
    /** Vrije sleutel/waarde-paren voor eigen gebruik. **/
    meta?: Record<string, string>
    /** Gesaniteerde HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Reactietype naar aantal. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Waar het media-item naartoe linkt wanneer erop geklikt wordt. **/
    linkUrl?: string
    /** Eén item per weergave. De widget kiest de beste pasvorm. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** De linktekst, zoals "Meld je nu aan". **/
    text?: string
    /** Een kop die bij de link wordt getoond. **/
    title?: string
    /** Een beschrijving die bij de link wordt getoond. **/
    description?: string
    url?: string
}
[inline-code-end]

Opmerkingen:

- Sommige van deze velden zijn gemarkeerd als `READONLY` - deze worden door de API geretourneerd maar kunnen niet worden ingesteld.
- De reacties op een bericht zijn gewone reacties waarvan de `urlId` `post:` is gevolgd door de bericht-id. Gebruik die waarde met de Comment API om reacties op een bericht te lezen of aan te maken.