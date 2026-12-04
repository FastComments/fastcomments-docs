`FeedPost` 对象表示 FastComments 信息流中的一篇帖子。信息流是由帖子组成的流，每篇帖子都有自己的评论线程，由 Feed 组件渲染。每篇帖子都有作者、可选的富文本内容、媒体和链接，并且可以打上标签以便对信息流进行过滤。

`FeedPost` 对象的结构如下：

[inline-code-attrs-start title = 'FeedPost 结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. 列出帖子时此字段作为 id 返回。 **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** 发布该帖子的 FastComments 或 SSO 用户的 id。 **/
    fromUserId?: string
    /** 未设置时从用户信息填充。 **/
    fromUserDisplayName?: string | null
    /** READONLY. 从用户信息填充。 **/
    fromUserAvatar?: string | null
    /** 用于过滤信息流。 **/
    tags?: string[]
    /** 仅供您自己使用而存储。信息流始终按最新优先排序。 **/
    weight?: number
    /** 仅供您自己使用的自由格式键/值对。 **/
    meta?: Record<string, string>
    /** 已清理的 HTML。 **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. 反应类型到数量的映射。 **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** 媒体项被点击时链接到的地址。 **/
    linkUrl?: string
    /** 每个尺寸版本一条记录。组件会选择最合适的版本。 **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** 链接文本，例如“立即注册”。 **/
    text?: string
    /** 与链接一起显示的标题。 **/
    title?: string
    /** 与链接一起显示的描述。 **/
    description?: string
    url?: string
}
[inline-code-end]

注意事项：

- 其中一些字段标记为 `READONLY` - 这些字段由 API 返回，但不能被设置。
- 帖子上的评论是普通评论，其 `urlId` 为 `post:` 后跟帖子 id。将该值与 Comment API 一起使用即可读取或创建帖子上的评论。