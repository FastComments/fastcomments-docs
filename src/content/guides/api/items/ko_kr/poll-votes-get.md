[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

하나의 투표(poll) 집계 뒤에 있는 개별 투표 기록을 오래된 순서부터 나열합니다. 반환되는 100개의 투표당 크레딧 1개가 소요됩니다.

투표는 댓글에 속하므로, 투표 기록은 한 번에 하나의 투표씩만 읽을 수 있으며 `commentId`가 필수입니다. `voterId`를 사용하여 특정 사용자가 어떻게 투표했는지 확인하거나, `optionId`를 사용하여 특정 옵션을 선택한 모든 사용자를 나열할 수 있습니다.

한 번의 호출당 최대 1000개의 투표 기록이 반환됩니다. 더 많은 기록을 페이징하려면 `skip`을 사용하세요.

투표의 `privacy` 설정이 존중됩니다: 익명 투표의 기록은 읽을 수 없으며, 요청은 `poll-anonymous` 오류로 실패합니다. 자세한 내용은 `PollVote` 구조를 참조하세요.

[inline-code-attrs-start title = 'PollVotes Get cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** 실패 시 포함됩니다. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### 옵션별 투표 수 집계

결과를 얻기 위해 이를 직접 합산할 필요가 없습니다 - 투표 자체에 집계 수가 포함되어 있습니다. 대신 `GET /api/v1/polls/:commentId`로 투표를 조회하고, 누가 투표했는지 알아야 할 때 이 API를 사용하세요.

### 페이지의 모든 투표

페이지 전체의 투표 기록을 나열하는 기능은 없습니다. 전체 페이지에 대한 보고서를 작성하려면 `GET /api/v1/comments`로 해당 페이지의 댓글을 가져옵니다. 이 응답에는 각 댓글의 투표와 그 집계 수가 포함되어 있으며, 이후 관심 있는 투표들의 기록을 읽으면 됩니다.