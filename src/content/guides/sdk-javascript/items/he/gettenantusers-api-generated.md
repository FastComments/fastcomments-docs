## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| skip | number | לא |  |

## תשובה

מחזיר: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetTenantUsersResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getTenantUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

// קריאה עם פרמטר נדרש בלבד
const response: GetTenantUsersResponse = await getTenantUsers(tenantId);

// קריאה עם פרמטר skip האופציונלי
const paginatedResponse: GetTenantUsersResponse = await getTenantUsers(tenantId, 10);

console.log(`Fetched ${paginatedResponse.users?.length ?? 0} tenant users`);
[inline-code-end]