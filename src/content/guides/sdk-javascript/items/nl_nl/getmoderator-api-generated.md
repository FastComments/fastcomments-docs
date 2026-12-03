## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Response

Retourneert: [`GetModeratorResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetModeratorResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getModerator Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1e0f1e2b34e300014a6d32';
const moderatorId: string = 'mod_8f4b9c2d1a7e';

const response: GetModeratorResponse = await getModerator(tenantId, moderatorId);

const status: APIStatus = response.status;
const moderator: APIModerator = response.moderator;

console.log(`Moderator ${moderator.name} loaded with status: ${status}`);
[inline-code-end]