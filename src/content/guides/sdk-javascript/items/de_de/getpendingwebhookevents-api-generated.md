## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Nein |  |
| externalId | string | Nein |  |
| eventType | string | Nein |  |
| type | string | Nein |  |
| domain | string | Nein |  |
| attemptCountGT | number | Nein |  |
| skip | number | Nein |  |

## Antwort

Gibt zurück: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPendingWebhookEventsResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'getPendingWebhookEvents Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

// Alle ausstehenden Events ohne Filter abrufen
const allResponse: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId);
[inline-code-end]