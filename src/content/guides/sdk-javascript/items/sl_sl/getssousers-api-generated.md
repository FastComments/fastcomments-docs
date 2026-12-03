## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vrne: [`GetSSOUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUsersResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer getSSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '55a76a5ab6571c2b567bc4f7';

const response: GetSSOUsersResponse = await getSSOUsers(tenantId);

const paginatedResponse: GetSSOUsersResponse = await getSSOUsers(tenantId, 20);

const firstUser: APISSOUser | undefined = paginatedResponse.users?.[0];

if (firstUser) {
    console.log(firstUser.email);
}
[inline-code-end]