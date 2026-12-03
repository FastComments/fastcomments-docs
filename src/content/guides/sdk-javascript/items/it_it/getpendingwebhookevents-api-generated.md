## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | No |  |
| externalId | string | No |  |
| eventType | string | No |  |
| type | string | No |  |
| domain | string | No |  |
| attemptCountGT | number | No |  |
| skip | number | No |  |

## Risposta

Restituisce: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPendingWebhookEventsResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPendingWebhookEvents'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

// Recupera tutti gli eventi in sospeso senza filtri
const allResponse: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId);
[inline-code-end]