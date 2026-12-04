Объект `FeedPost` представляет публикацию в ленте FastComments. Лента — это поток публикаций со своими ветками комментариев, который отображается виджетом Feed. У каждой публикации есть автор, необязательный форматированный контент, медиа и ссылки, а также теги, по которым ленту можно фильтровать.

Структура объекта `FeedPost` выглядит следующим образом:

[inline-code-attrs-start title = 'Структура FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. При получении списка публикаций возвращается как id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Идентификатор пользователя FastComments или SSO, создавшего публикацию. **/
    fromUserId?: string
    /** Заполняется из данных пользователя, если не задано. **/
    fromUserDisplayName?: string | null
    /** READONLY. Заполняется из данных пользователя. **/
    fromUserAvatar?: string | null
    /** Используется для фильтрации ленты. **/
    tags?: string[]
    /** Сохраняется для вашего собственного использования. Ленты всегда упорядочены от новых к старым. **/
    weight?: number
    /** Произвольные пары ключ/значение для вашего собственного использования. **/
    meta?: Record<string, string>
    /** Очищенный HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Тип реакции и её количество. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Куда ведёт элемент медиа при нажатии. **/
    linkUrl?: string
    /** Одна запись на каждый вариант размера. Виджет выбирает наиболее подходящий. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Текст ссылки, например "Зарегистрируйтесь сейчас". **/
    text?: string
    /** Заголовок, отображаемый вместе со ссылкой. **/
    title?: string
    /** Описание, отображаемое вместе со ссылкой. **/
    description?: string
    url?: string
}
[inline-code-end]

Примечания:

- Некоторые из этих полей помечены как `READONLY` — они возвращаются API, но не могут быть установлены.
- Комментарии к публикации — это обычные комментарии, у которых `urlId` имеет значение `post:`, за которым следует идентификатор публикации. Используйте это значение с Comment API, чтобы читать или создавать комментарии к публикации.