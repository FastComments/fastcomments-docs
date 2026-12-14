[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

ניתן לאחזר דפים בודדים לפי ה-`urlId` המתאים להם. זה יכול להיות שימושי לחיפוש כותרות דפים או מספרי תגובות.

כדי לקבל מספרי תגובות עבור דפים רבים בבת אחת, השתמשו ב-[endpoint לספירת תגובות בכמות](/guide-comment-count-widgets.html#comment-count-apis), שמקבל עד 2,000 ערכי `urlId` בקריאה אחת.

[inline-code-attrs-start title = 'דוגמת cURL לדף לפי URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת Page By URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובה עבור Page by URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### טיפ שימושי

זכרו לבצע URI Encode לערכים כמו ה-`urlId`.