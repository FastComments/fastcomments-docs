## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | नहीं |  |
| externalId | string | नहीं |  |
| eventType | string | नहीं |  |
| type | string | नहीं |  |
| domain | string | नहीं |  |
| attemptCountGT | number | नहीं |  |
| skip | number | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetPendingWebhookEventsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPendingWebhookEventsResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getPendingWebhookEvents उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

// सभी लंबित इवेंट बिना फ़िल्टर के प्राप्त करें
const allResponse: GetPendingWebhookEventsResponse = await getPendingWebhookEvents(tenantId);
[inline-code-end]