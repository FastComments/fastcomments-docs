## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Response

Retourneert: [`GetTenantUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUserResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getTenantUser Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'example-tenant';
const userId: string = 'user-abc-123';

const response: GetTenantUserResponse = await getTenantUser(tenantId, userId);

if (response.status === 'success') {
  const user: APITenantUser | undefined = response.user;
  console.log(`Tenant user ${userId} retrieved for tenant ${tenantId}`);
  console.log(`Email frequency: ${user?.digestEmailFrequency ?? 'not set'}`);
}
[inline-code-end]