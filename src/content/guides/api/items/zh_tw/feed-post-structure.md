`FeedPost` 物件代表 FastComments 動態消息中的一篇貼文。動態消息是由貼文組成的串流，每篇貼文都有自己的留言串，由 Feed 小工具呈現。每篇貼文都有作者、可選的豐富內容、媒體與連結，並且可以加上標籤，以便對動態消息進行篩選。

`FeedPost` 物件的結構如下：

[inline-code-attrs-start title = 'FeedPost 結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

注意事項：

- 部分欄位標記為 `READONLY` - 這些欄位會由 API 回傳，但無法設定。
- 貼文上的留言是一般留言，其 `urlId` 為 `post:` 加上貼文 id。請將該值與 Comment API 搭配使用，以讀取或建立貼文上的留言。