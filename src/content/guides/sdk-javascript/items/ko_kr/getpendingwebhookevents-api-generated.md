## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 아니요 |  |
| externalId | string | 아니요 |  |
| eventType | string | 아니요 |  |
| type | string | 아니요 |  |
| domain | string | 아니요 |  |
| attemptCountGT | number | 아니요 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPendingWebhookEventsResponse.ts)

## 예제

[inline-code-attrs-start title = 'getPendingWebhookEvents 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId, {
    commentId: 'cmt_8842f0a1',
    eventType: 'comment-created',
    attemptCountGT: 2,
    skip: 0
});

const status: APIStatus = response.status;
const events: APIPendingWebhookEvent[] = response.events;

for (const event of events) {
    const comment: APIPendingWebhookEventComment = event.comment;
    console.log(`Event ${event.id} for comment ${comment.rawValue} (attempts: ${event.attemptCount})`);
}

// 필터 없이 모든 대기 중인 이벤트 가져오기
const allResponse: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId);
[inline-code-end]