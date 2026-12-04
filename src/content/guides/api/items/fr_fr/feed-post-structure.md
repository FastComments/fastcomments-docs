Un objet `FeedPost` représente une publication dans un fil FastComments. Un fil est un flux de publications avec leurs propres fils de commentaires, rendu par le widget Feed. Chaque publication a un auteur, un contenu riche optionnel, des médias et des liens, et peut être étiquetée afin qu'un fil puisse être filtré.

La structure de l'objet `FeedPost` est la suivante :

[inline-code-attrs-start title = 'Structure de FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

Remarques :

- Certains de ces champs sont marqués `READONLY` - ils sont renvoyés par l'API mais ne peuvent pas être définis.
- Les commentaires d'une publication sont des commentaires ordinaires dont le `urlId` est `post:` suivi de l'identifiant de la publication. Utilisez cette valeur avec l'API Comment pour lire ou créer des commentaires sur une publication.