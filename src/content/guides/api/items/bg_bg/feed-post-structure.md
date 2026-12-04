Обектът `FeedPost` представлява публикация в поток на FastComments. Потокът (feed) е последователност от публикации със собствени нишки за коментари, изобразявани от Feed уиджета. Всяка публикация има автор, незадължително богато съдържание, медия и връзки, и може да бъде маркирана с тагове, така че потокът да може да се филтрира.

Структурата на обекта `FeedPost` е следната:

[inline-code-attrs-start title = 'Структура на FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. При извличане на публикации това се връща като id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Идентификаторът на FastComments или SSO потребителя, автор на публикацията. **/
    fromUserId?: string
    /** Попълва се от потребителя, ако не е зададено. **/
    fromUserDisplayName?: string | null
    /** READONLY. Попълва се от потребителя. **/
    fromUserAvatar?: string | null
    /** Използва се за филтриране на поток. **/
    tags?: string[]
    /** Съхранява се за ваша употреба. Потоките винаги са подредени от най-новите към най-старите. **/
    weight?: number
    /// Свободни ключ/стойност двойки за ваша употреба. **/
    meta?: Record<string, string>
    /** Санитизиран HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Тип реакция към брой. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Къде води медийният елемент при кликване. **/
    linkUrl?: string
    /// По един запис за всяка версия. Уиджетът избира най-подходящата. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Текстът на връзката, например "Регистрирайте се сега". **/
    text?: string
    /** Заглавие, показвано заедно с връзката. **/
    title?: string
    /** Описание, показвано заедно с връзката. **/
    description?: string
    url?: string
}
[inline-code-end]

Забележки:

- Някои от тези полета са маркирани като `READONLY` - те се връщат от API, но не могат да бъдат задавани.
- Коментарите на публикация са обикновени коментари, чийто `urlId` е `post:`, последвано от идентификатора на публикацията. Използвайте тази стойност с Comment API, за да четете или създавате коментари на публикация.