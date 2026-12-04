Obiekt `FeedPost` reprezentuje wpis w feedzie FastComments. Feed to strumień wpisów z własnymi wątkami komentarzy, renderowany przez widżet Feed. Każdy wpis ma autora, opcjonalną treść sformatowaną, media i linki, oraz może być otagowany, aby feed mógł być filtrowany.

Struktura obiektu `FeedPost` wygląda następująco:

[inline-code-attrs-start title = 'Struktura FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Przy pobieraniu wpisów zwracane jako id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Identyfikator użytkownika FastComments lub SSO, który napisał wpis. **/
    fromUserId?: string
    /** Uzupełniane z danych użytkownika, jeśli nie ustawiono. **/
    fromUserDisplayName?: string | null
    /** READONLY. Uzupełniane z danych użytkownika. **/
    fromUserAvatar?: string | null
    /** Służy do filtrowania feedu. **/
    tags?: string[]
    /** Przechowywane do własnego użytku. Feedy są zawsze sortowane od najnowszych. **/
    weight?: number
    /** Dowolne pary klucz/wartość do własnego użytku. **/
    meta?: Record<string, string>
    /** Oczyszczony HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Typ reakcji do liczby. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Dokąd prowadzi element mediów po kliknięciu. **/
    linkUrl?: string
    /** Jeden wpis na wersję. Widżet wybiera najlepsze dopasowanie. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Tekst linku, np. "Zarejestruj się teraz". **/
    text?: string
    /** Nagłówek wyświetlany z linkiem. **/
    title?: string
    /** Opis wyświetlany z linkiem. **/
    description?: string
    url?: string
}
[inline-code-end]

Uwagi:

- Niektóre z tych pól są oznaczone jako `READONLY` - są zwracane przez API, ale nie można ich ustawiać.
- Komentarze pod wpisem to zwykłe komentarze, których `urlId` to `post:` po którym następuje identyfikator wpisu. Użyj tej wartości z Comment API, aby odczytać lub utworzyć komentarze pod wpisem.