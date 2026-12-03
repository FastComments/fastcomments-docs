## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Antwort

Gibt zurück: [`GetSSOUserByIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByIdAPIResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'getSSOUserById Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123456';
const ssoUserId: string = 'user_98765';

const response: GetSSOUserByIdAPIResponse = await getSSOUserById(tenantId, ssoUserId);

const user: APISSOUser | undefined = response.user;
if (user) {
  console.log(`SSO user email: ${user.email}`);
}
[inline-code-end]