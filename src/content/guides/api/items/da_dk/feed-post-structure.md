Et `FeedPost`-objekt repræsenterer et opslag i en FastComments-feed. En feed er en strøm af opslag med deres egne kommentartråde, som gengives af Feed-widgetten. Hvert opslag har en forfatter, valgfrit rigt indhold, medier og links, og kan tagges, så en feed kan filtreres.

Strukturen for `FeedPost`-objektet er som følger:

[inline-code-attrs-start title = 'FeedPost Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Returneres som id ved listning af opslag. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Id\'et for den FastComments- eller SSO-bruger, der har skrevet opslaget. **/
    fromUserId?: string
    /** Udfyldes fra brugeren, hvis ikke angivet. **/
    fromUserDisplayName?: string | null
    /** READONLY. Udfyldes fra brugeren. **/
    fromUserAvatar?: string | null
    /** Bruges til at filtrere en feed. **/
    tags?: string[]
    /** Gemmes til din egen brug. Feeds sorteres altid med de nyeste først. **/
    weight?: number
    /** Frie nøgle/værdi-par til din egen brug. **/
    meta?: Record<string, string>
    /** Saniteret HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Reaktionstype til antal. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Hvor medieelementet linker til, når der klikkes. **/
    linkUrl?: string
    /** Én post pr. rendition. Widgetten vælger den bedste pasform. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Linkteksten, f.eks. "Tilmeld dig nu". **/
    text?: string
    /** En overskrift, der vises sammen med linket. **/
    title?: string
    /** En beskrivelse, der vises sammen med linket. **/
    description?: string
    url?: string
}
[inline-code-end]

Bemærkninger:

- Nogle af disse felter er markeret `READONLY` - de returneres af API\'et, men kan ikke angives.
- Kommentarerne på et opslag er almindelige kommentarer, hvis `urlId` er `post:` efterfulgt af opslagets id. Brug denne værdi med Comment API\'et til at læse eller oprette kommentarer på et opslag.