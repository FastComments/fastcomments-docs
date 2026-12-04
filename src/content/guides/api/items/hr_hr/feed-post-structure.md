Objekt `FeedPost` predstavlja objavu u FastComments feedu. Feed je tok objava sa svojim nitima komentara, koji se prikazuje pomoću Feed widgeta. Svaka objava ima autora, opcionalni bogati sadržaj, medije i poveznice, te se može označiti oznakama kako bi se feed mogao filtrirati.

Struktura objekta `FeedPost` je sljedeća:

[inline-code-attrs-start title = 'Struktura FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Listing posts returns this as id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** The id of the FastComments or SSO user that authored the post. **/
    fromUserId?: string
    /** Filled from the user when not set. **/
    fromUserDisplayName?: string | null
    /** READONLY. Filled from the user. **/
    fromUserAvatar?: string | null
    /** Used to filter a feed. **/
    tags?: string[]
    /** Stored for your own use. Feeds are always ordered newest first. **/
    weight?: number
    /** Free-form key/value pairs for your own use. **/
    meta?: Record<string, string>
    /** Sanitized HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Reaction type to count. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Where the media item links to when clicked. **/
    linkUrl?: string
    /** One entry per rendition. The widget picks the best fit. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** The link text, like "Sign up now". **/
    text?: string
    /** A heading shown with the link. **/
    title?: string
    /** A description shown with the link. **/
    description?: string
    url?: string
}
[inline-code-end]

Napomene:

- Neka od ovih polja označena su kao `READONLY` - API ih vraća, ali se ne mogu postaviti.
- Komentari na objavi su obični komentari čiji je `urlId` `post:` nakon čega slijedi id objave. Tu vrijednost koristite s Comment API-jem za čitanje ili stvaranje komentara na objavi.