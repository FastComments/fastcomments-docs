## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| id | string | Sì |  |

## Risposta

Restituisce: [`GetSSOUserByIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByIdAPIResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getSSOUserById'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123456';
const ssoUserId: string = 'user_98765';

const response: GetSSOUserByIdAPIResponse = await getSSOUserById(tenantId, ssoUserId);

const user: APISSOUser | undefined = response.user;
if (user) {
  console.log(`SSO user email: ${user.email}`);
}
[inline-code-end]