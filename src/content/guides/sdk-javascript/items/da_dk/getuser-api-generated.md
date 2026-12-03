## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Svar

Returnerer: [`GetUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getUser Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const userId: string = 'user_789';

const response: GetUserResponse = await getUser(tenantId, userId);

const status: APIStatus = response.status;
const user: APIUser = response.user;

console.log(`Fetched user ${user.name} with status ${status}`);
[inline-code-end]