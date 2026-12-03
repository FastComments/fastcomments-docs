## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vraća: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## Primjer

[inline-code-attrs-start title = 'getTenantUsers primjer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// Poziv samo s obaveznim parametrom
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// Poziv s neobaveznim parametrom skip
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Dohvaćeno ${paginatedResponse.users?.length ?? 0} korisnika najmoprimca`);
[inline-code-end]