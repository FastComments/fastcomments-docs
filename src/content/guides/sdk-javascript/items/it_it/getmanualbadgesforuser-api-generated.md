## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| badgesUserId | string | No |  |
| commentId | string | No |  |
| sso | string | No |  |

## Risposta

Restituisce: [`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserManualBadgesResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getManualBadgesForUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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