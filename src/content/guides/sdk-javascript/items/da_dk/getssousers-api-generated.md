## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| skip | number | Nej |  |

## Svar

Returnerer: [`GetSSOUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUsersResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'getSSOUsers Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '55a76a5ab6571c2b567bc4f7';

const response: GetSSOUsersResponse = await getSSOUsers(tenantId);

const paginatedResponse: GetSSOUsersResponse = await getSSOUsers(tenantId, 20);

const firstUser: APISSOUser | undefined = paginatedResponse.users?.[0];

if (firstUser) {
    console.log(firstUser.email);
}
[inline-code-end]