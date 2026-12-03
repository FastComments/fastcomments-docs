## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vraća: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## Primer

[inline-code-attrs-start title = 'getTenantUsers primer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// Poziv samo sa obaveznim parametrom
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// Poziv sa opcionim parametrom skip
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Fetched ${paginatedResponse.users?.length ?? 0} tenant users`);
[inline-code-end]