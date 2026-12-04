`FeedPost` 객체는 FastComments 피드의 게시물을 나타냅니다. 피드는 각각 자체 댓글 스레드를 가진 게시물들의 스트림으로, Feed 위젯에 의해 렌더링됩니다. 모든 게시물에는 작성자, 선택적 리치 콘텐츠, 미디어 및 링크가 있으며, 태그를 지정하여 피드를 필터링할 수 있습니다.

`FeedPost` 객체의 구조는 다음과 같습니다:

[inline-code-attrs-start title = 'FeedPost 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. 게시물 목록 조회 시 id로 반환됩니다. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** 게시물을 작성한 FastComments 또는 SSO 사용자의 id입니다. **/
    fromUserId?: string
    /** 설정되지 않은 경우 사용자 정보로부터 채워집니다. **/
    fromUserDisplayName?: string | null
    /** READONLY. 사용자 정보로부터 채워집니다. **/
    fromUserAvatar?: string | null
    /** 피드를 필터링하는 데 사용됩니다. **/
    tags?: string[]
    /** 사용자의 용도에 맞게 저장됩니다. 피드는 항상 최신순으로 정렬됩니다. **/
    weight?: number
    /** 사용자의 용도에 맞게 사용할 수 있는 자유 형식의 키/값 쌍입니다. **/
    meta?: Record<string, string>
    /** 살균 처리된 HTML입니다. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. 반응 유형별 개수입니다. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** 미디어 항목 클릭 시 이동하는 링크입니다. **/
    linkUrl?: string
    /** 렌디션당 하나의 항목입니다. 위젯이 가장 적합한 것을 선택합니다. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** "지금 가입하기"와 같은 링크 텍스트입니다. **/
    text?: string
    /** 링크와 함께 표시되는 제목입니다. **/
    title?: string
    /** 링크와 함께 표시되는 설명입니다. **/
    description?: string
    url?: string
}
[inline-code-end]

참고:

- 일부 필드는 `READONLY`로 표시되어 있습니다 - 이 필드들은 API에서 반환되지만 설정할 수는 없습니다.
- 게시물의 댓글은 `urlId`가 `post:` 뒤에 게시물 id가 붙는 형태인 일반 댓글입니다. Comment API와 함께 해당 값을 사용하여 게시물의 댓글을 읽거나 생성할 수 있습니다.