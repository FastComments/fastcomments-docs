## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| badgesUserId | string | Nein |  |
| commentId | string | Nein |  |
| sso | string | Nein |  |

## Antwort

Gibt zurück: [`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserManualBadgesResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'getManualBadgesForUser Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f6g7h8i9j';

const response: GetUserManualBadgesResponse = await getManualBadgesForUser({
  tenantId,
  badgesUserId: 'user-abc-123'
});

console.log(response.status, response.badges);

const commentScoped: GetUserManualBadgesResponse = await getManualBadgesForUser({
  tenantId,
  commentId: 'comment-xyz-789',
  sso: 'ey.abc.example-sso-token'
});

console.log(commentScoped.status);
[inline-code-end]