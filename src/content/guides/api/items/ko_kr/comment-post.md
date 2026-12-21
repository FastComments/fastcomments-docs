[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API 엔드포인트는 댓글을 생성할 수 있는 기능을 제공합니다.

일반적인 사용 사례로는 커스텀 UI, 통합 또는 가져오기(import)가 있습니다.

참고 사항:

- 이 API는 원하는 경우 댓글 위젯을 "실시간(live)"으로 업데이트할 수 있습니다(이 경우 `creditsCost`가 `1`에서 `2`로 증가합니다).
- 이메일이 제공되면 이 API는 자동으로 우리 시스템에 사용자 객체를 생성합니다.
- 이메일은 다르지만 사용자 이름이 같은 두 개의 댓글을 저장하려고 하면 두 번째 댓글에서 오류가 발생합니다.
- `parentId`를 지정하고 자식 댓글의 `notificationSentForParent`가 false인 경우, **부모 댓글에 대한 알림을 보내게 됩니다**. 이 작업은 매시간 수행됩니다(발송되는 이메일 수를 줄이기 위해 알림을 일괄 처리합니다).
- 사용자 생성 시 환영 이메일이나 댓글 확인 이메일을 보내려면 쿼리 파라미터에서 `sendEmails`를 `true`로 설정하십시오.
- 이 API를 통해 생성된 댓글은 관리자 앱의 분석(Analytics) 및 검토(Moderation) 페이지에 표시됩니다.
- 설정이 켜져 있는 경우, "금지어(bad words)"는 여전히 댓글 작성자 이름과 댓글 텍스트에서 마스킹됩니다.
- 이 API를 통해 생성된 댓글도 원하는 경우 스팸 검사를 받을 수 있습니다.
- Customization Rule 관리 페이지를 통해 구성된 최대 댓글 길이와 같은 구성 설정은 여기에도 적용됩니다.

댓글 위젯에 표시되기 위해 제출해야 하는 최소 데이터는 다음과 같습니다:

[inline-code-attrs-start title = '최소 댓글 POST cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

좀 더 현실적인 요청은 다음과 같을 수 있습니다:

[inline-code-attrs-start title = '댓글 POST cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = '댓글 POST 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** 동일한 urlId를 가진 댓글 위젯 인스턴스를 보고 있는 사용자에게 댓글이 "실시간(live)"으로 표시되어야 하는지 여부. 참고: 크레딧 비용이 1에서 2로 두 배가 됩니다. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '댓글 POST 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** 실패 시 포함됩니다. **/
    reason?: string
    /** 생성된 댓글입니다. **/
    comment?: Comment
    /** 연관된 사용자로, 이미 존재했을 수도 있고 아닐 수도 있습니다. **/
    user?: User
}
[inline-code-end]