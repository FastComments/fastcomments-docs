Objekt `FeedPost` predstavlja objavo v viru (feed) FastComments. Vir je tok objav z lastnimi niti komentarjev, ki jih prikaže Feed widget. Vsaka objava ima avtorja, neobvezno bogato vsebino, medije in povezave, lahko pa je označena z oznakami, da je vir mogoče filtrirati.

Struktura objekta `FeedPost` je naslednja:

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

Opombe:

- Nekatera od teh polj so označena kot `READONLY` - API jih vrne, vendar jih ni mogoče nastaviti.
- Komentarji na objavi so običajni komentarji, katerih `urlId` je `post:` sledi ID objave. To vrednost uporabite s Comment API za branje ali ustvarjanje komentarjev na objavi.