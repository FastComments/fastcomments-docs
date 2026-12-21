[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

API זו משתמשת בעימוד, המסופק באמצעות פרמטר השאילתה `skip`. TenantUsers מוחזרים בדפים של `100`, ממוינים לפי `signUpDate`, `username` ו-`id`.

העלות מבוססת על מספר משתמשי הטננט שהוחזרו, בתעריף של `1 קרדיט לכל 10` משתמשי טננט שהוחזרו.

[inline-code-attrs-start title = 'דוגמת cURL ל-TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** מספר משתמשי הטננט לדילוג לצורך עימוד. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובה של TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]