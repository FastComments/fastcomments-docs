[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API 엔드포인트는 단일 댓글을 업데이트하는 기능을 제공합니다.

참고 사항:

- 이 API는 원하는 경우 댓글 위젯을 "라이브"로 업데이트할 수 있습니다(기본 `creditsCost`가 `1`에서 `2`로 증가합니다).
  - 이를 통해 페이지 간 댓글을 "라이브"로 마이그레이션할 수 있습니다(`urlId` 변경).
  - 마이그레이션은 페이지가 미리 계산되고 CPU 집약적이기 때문에 추가 `2` 크레딧이 소요됩니다.
- 생성 API와 달리, 이 API는 이메일이 제공되더라도 시스템에서 사용자 객체를 자동으로 생성하지 않습니다.
- 이 API를 통해 업데이트된 댓글도 원하는 경우 스팸 검사를 수행할 수 있습니다.
- Customization Rule 관리 페이지를 통해 구성된 최대 댓글 길이와 같은 설정은 여기에도 적용됩니다.
- 사용자가 자신의 댓글 텍스트를 업데이트할 수 있도록 하려면 요청 본문에 `comment`만 지정하면 됩니다. 결과 `commentHTML`은 자동으로 생성됩니다.
  - `comment`와 `commentHTML`을 모두 정의하면 HTML이 자동으로 생성되지 않습니다.
  - 사용자가 새 텍스트에 멘션이나 해시태그를 추가하면 `POST` API와 마찬가지로 처리됩니다.
- 댓글의 `commenterEmail`을 업데이트할 때는 `userId`도 함께 지정하는 것이 좋습니다. 그렇지 않으면 해당 이메일을 가진 사용자가 귀하의 테넌트에 속해 있는지 확인해야 하며, 그렇지 않으면 요청이 실패합니다.
- 대상 댓글이 잠겨 있는 경우(`isLocked: true`), 요청은 `code: 'locked'`와 함께 거부됩니다. 먼저 댓글 잠금을 해제하고, 업데이트한 후, 원하는 경우 다시 잠그세요.


[inline-code-attrs-start title = '최소 댓글 PATCH cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = '댓글 PATCH 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** 업데이트를 수행하는 사용자. 원하는 경우 댓글을 편집할 수 있는지 확인하는 데 사용할 수 있습니다.  **/
    contextUserId?: string
	/** 새 댓글이 스팸처럼 보이는지 확인할지 여부?  **/
    doSpamCheck?: 'true' | 'false'
	/** 동일한 urlId를 가진 댓글 위젯 인스턴스를 보는 사용자에게 댓글이 "라이브"로 표시되어야 하는지 여부. 참고: 크레딧 비용이 1에서 2로 두 배가 됩니다. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '댓글 PATCH 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** 실패 시 포함됩니다. **/
    reason?: string
}
[inline-code-end]