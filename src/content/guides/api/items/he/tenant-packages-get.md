[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

API זו משתמשת בעימוד, המסופק באמצעות פרמטר השאילתה `skip`. TenantPackages מוחזרים בדפים של `100`, ממוינים לפי `createdAt` ו-`id`.

העלות מבוססת על מספר חבילות הטננט שהוחזרו, בתעריף של `1 קרדיט לכל 10` חבילות טננט שהוחזרו.

[inline-code-attrs-start title = 'דוגמת cURL ל-TenantPackage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** מספר חבילות הטננט לדילוג לצורך עימוד. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]