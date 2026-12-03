## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| id | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`GetTenantUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUserResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getTenantUser उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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