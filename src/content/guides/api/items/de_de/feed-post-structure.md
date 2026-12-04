Ein `FeedPost`-Objekt repräsentiert einen Beitrag in einem FastComments-Feed. Ein Feed ist ein Stream von Beiträgen mit eigenen Kommentar-Threads, gerendert vom Feed-Widget. Jeder Beitrag hat einen Autor, optionalen Rich-Content, Medien und Links und kann getaggt werden, sodass ein Feed gefiltert werden kann.

Die Struktur des `FeedPost`-Objekts ist wie folgt:

[inline-code-attrs-start title = 'FeedPost-Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Wird beim Auflisten von Beiträgen als id zurückgegeben. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Die ID des FastComments- oder SSO-Benutzers, der den Beitrag verfasst hat. **/
    fromUserId?: string
    /** Wird vom Benutzer übernommen, wenn nicht gesetzt. **/
    fromUserDisplayName?: string | null
    /** READONLY. Wird vom Benutzer übernommen. **/
    fromUserAvatar?: string | null
    /** Wird zum Filtern eines Feeds verwendet. **/
    tags?: string[]
    /** Für Ihre eigene Verwendung gespeichert. Feeds werden immer mit den neuesten Beiträgen zuerst sortiert. **/
    weight?: number
    /** Freie Schlüssel/Wert-Paare für Ihre eigene Verwendung. **/
    meta?: Record<string, string>
    /** Bereinigtes HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Reaktionstyp zu Anzahl. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Wohin das Medienelement beim Klicken verlinkt. **/
    linkUrl?: string
    /** Ein Eintrag pro Variante. Das Widget wählt die am besten passende. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Der Linktext, z. B. "Jetzt anmelden". **/
    text?: string
    /** Eine Überschrift, die mit dem Link angezeigt wird. **/
    title?: string
    /** Eine Beschreibung, die mit dem Link angezeigt wird. **/
    description?: string
    url?: string
}
[inline-code-end]

Hinweise:

- Einige dieser Felder sind als `READONLY` markiert – diese werden von der API zurückgegeben, können aber nicht gesetzt werden.
- Die Kommentare zu einem Beitrag sind reguläre Kommentare, deren `urlId` `post:` gefolgt von der Beitrags-ID ist. Verwenden Sie diesen Wert mit der Comment-API, um Kommentare zu einem Beitrag zu lesen oder zu erstellen.