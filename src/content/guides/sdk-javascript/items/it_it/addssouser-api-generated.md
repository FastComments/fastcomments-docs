## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| createAPISSOUserData | CreateAPISSOUserData | Sì |  |

## Risposta

Restituisce: [`AddSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/AddSSOUserAPIResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di addSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a4b6c8f9d1e2f3a4b5c6d';

const ssoUserData: CreateAPISSOUserData = {
  id: 'user-12345',
  username: 'jane_doe',
  email: 'jane.doe@acmecorp.com',
  avatar: 'https://acmecorp.com/avatars/jane-doe.png',
  isAdmin: false
};

const response: AddSSOUserAPIResponse = await addSSOUser(tenantId, ssoUserData);

const createdUser: APISSOUser | undefined = response.user;
console.log(`SSO user created: ${createdUser?.id ?? 'unknown'}`);
[inline-code-end]