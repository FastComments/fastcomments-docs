## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Ні |  |
| externalId | string | Ні |  |
| eventType | string | Ні |  |
| type | string | Ні |  |
| domain | string | Ні |  |
| attemptCountGT | number | Ні |  |
| skip | number | Ні |  |

## Відповідь

Повертає: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPendingWebhookEventsResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getPendingWebhookEvents'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

// Отримати всі очікувані події без фільтрів
const allResponse: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId);
[inline-code-end]