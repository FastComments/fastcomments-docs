[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

API זה מחזיר tenants המנוהלים על ידי ה-tenant שלך.

עימוד מסופק באמצעות פרמטר השאילתה `skip`. ה-tenants מוחזרים בעמודים של `100`, ממוינים לפי `signUpDate` ו-`id`.

העלות מבוססת על מספר ה-tenants שהוחזרו, בתשלום של `1 credit per 10` tenants שהוחזרו.

[inline-code-attrs-start title = 'דוגמת cURL ל-Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

ניתן להגדיר פרמטרים של `meta` על אובייקטי `Tenant` ולבצע שאילתה עבור tenants תואמים. לדוגמה, עבור המפתח `someKey` וערך ה-meta `some-value`, נוכל
לבנות אובייקט JSON עם צמד מפתח/ערך זה ולאחר מכן לקודד אותו ב-URI כפרמטר שאילתה לסינון:

[inline-code-attrs-start title = 'דוגמת cURL לשאילתת Tenant לפי Meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** מספר ה-tenants לדלג עליהם לצורך עימוד. **/
    skip?: number
    /** סינון לפי פרמטרים של meta. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]