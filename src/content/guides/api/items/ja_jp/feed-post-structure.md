`FeedPost` オブジェクトは、FastComments フィード内の投稿を表します。フィードとは、それぞれ独自のコメントスレッドを持つ投稿のストリームであり、Feed ウィジェットによってレンダリングされます。すべての投稿には作成者がおり、オプションでリッチコンテンツ、メディア、リンクを含めることができ、タグを付けてフィードをフィルタリングできるようにすることもできます。

`FeedPost` オブジェクトの構造は以下の通りです:

[inline-code-attrs-start title = 'FeedPost の構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. 投稿一覧を取得すると、これが id として返されます。 **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** 投稿を作成した FastComments または SSO ユーザーの id。 **/
    fromUserId?: string
    /** 設定されていない場合、ユーザー情報から補完されます。 **/
    fromUserDisplayName?: string | null
    /** READONLY. ユーザー情報から補完されます。 **/
    fromUserAvatar?: string | null
    /** フィードのフィルタリングに使用されます。 **/
    tags?: string[]
    /** 独自の用途のために保存されます。フィードは常に新しい順に並べられます。 **/
    weight?: number
    /** 独自の用途に使える自由形式のキー/値ペア。 **/
    meta?: Record<string, string>
    /** サニタイズ済みの HTML。 **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. リアクションタイプからカウントへのマップ。 **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** メディアアイテムがクリックされたときのリンク先。 **/
    linkUrl?: string
    /** 各レンディションに 1 エントリ。ウィジェットが最適なものを選択します。 **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** リンクのテキスト。例: "今すぐ登録"。 **/
    text?: string
    /** リンクと共に表示される見出し。 **/
    title?: string
    /** リンクと共に表示される説明。 **/
    description?: string
    url?: string
}
[inline-code-end]

注意点:

- 一部のフィールドには `READONLY` のマークが付いています - これらは API から返されますが、設定することはできません。
- 投稿へのコメントは、`urlId` が `post:` の後に投稿 id が続く形式の通常のコメントです。この値を Comment API と共に使用して、投稿へのコメントの読み取りや作成を行います。