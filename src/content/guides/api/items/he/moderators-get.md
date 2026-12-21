[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

API זה משתמש בעימוד, המסופק באמצעות פרמטר השאילתה `skip`. המנחים (Moderators) מוחזרים בדפים של `100`, ממוינים לפי `createdAt` ו-`id`.

העלות מבוססת על מספר המנחים שהוחזרו, בתמורה ל-`1 קרדיט לכל 10` מנחים שהוחזרו.

[inline-code-attrs-start title = 'דוגמת cURL למנחה'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת מנחה'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** מספר המנחים לדילוג לצורך עימוד. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת מנחה'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]