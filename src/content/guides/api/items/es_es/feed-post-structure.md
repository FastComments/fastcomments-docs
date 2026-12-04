Un objeto `FeedPost` representa una publicación en un feed de FastComments. Un feed es un flujo de publicaciones con sus propios hilos de comentarios, renderizado por el widget Feed. Cada publicación tiene un autor, contenido enriquecido opcional, medios y enlaces, y puede etiquetarse para que un feed pueda filtrarse.

La estructura del objeto `FeedPost` es la siguiente:

[inline-code-attrs-start title = 'Estructura de FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

Notas:

- Algunos de estos campos están marcados como `READONLY` - son devueltos por la API pero no pueden establecerse.
- Los comentarios de una publicación son comentarios normales cuyo `urlId` es `post:` seguido del id de la publicación. Use ese valor con la API de Comment para leer o crear comentarios en una publicación.