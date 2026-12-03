## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vrne: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer getTenantUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// Klic samo z obveznim parametrom
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// Klic z neobveznim parametrom skip
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Pridobljenih ${paginatedResponse.users?.length ?? 0} uporabnikov najemnika`);
[inline-code-end]