[api-resource-header-start name = 'SSOUser'; route = 'GET /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

מסלול זה מחזיר משתמשי SSO בדפים של `100`. מיספור עמודים מסופק באמצעות הפרמטר `skip`. המשתמשים ממוינים לפי `signUpDate` ו-`id` שלהם.

העלות מבוססת על מספר משתמשי ה-SSO שהוחזרו, בתעריף של `1 קרדיט לכל 30` משתמשי SSO שהוחזרו, עם מינימום של `1`.

[inline-code-attrs-start title = 'דוגמת cURL ל-SSOUsers'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/sso-users?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובה של SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    users: SSOUser[]
}
[inline-code-end]