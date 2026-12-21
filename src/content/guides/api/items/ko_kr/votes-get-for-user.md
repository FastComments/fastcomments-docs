[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

특정 `urlId`에 대해 사용자가 남긴 투표를 가져올 수 있습니다. `userId`를 받으며, 이는 FastComments.com 사용자 또는 `SSO User`일 수 있습니다.

비용은 반환되는 투표 수에 따라 결정되며, 반환된 투표 `1000개당 1 크레딧`의 비용이 들고 최소 `1`입니다.

이 기능은 사용자가 특정 댓글에 투표했는지 표시하려는 경우 유용합니다. 댓글을 가져올 때 동일한 `urlId`에 대해 이 API를 사용자와 함께 동시에 호출하면 됩니다.

익명 투표를 사용하는 경우에는 `anonUserId`를 대신 전달해야 합니다.

[inline-code-attrs-start title = '사용자 투표 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = '익명 사용자 투표 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

익명 투표는 `appliedAuthorizedVotes` 목록에 표시됩니다. API 키를 통해 API로 생성되었기 때문에 인증된 것으로 간주됩니다.

[inline-code-attrs-start title = '사용자 투표 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = '사용자 투표 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** 실패 시 포함됩니다. **/
    reason?: string
    /** 인증되고 검증된 투표로, 해당 댓글에 적용되었습니다. **/
    appliedAuthorizedVotes: Vote[]
    /** 검증 대기 중인 투표로, 아직 해당 댓글에 적용되지 않았습니다. **/
    pendingVotes: Vote[]
}
[inline-code-end]