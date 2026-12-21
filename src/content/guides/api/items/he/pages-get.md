[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

כרגע ניתן למשוך את כל הדפים (או דף בודד באמצעות `/by-url-id`) המשויכים לחשבון שלך בלבד. אם תרצה חיפוש מפורט יותר, [פנה אלינו](https://fastcomments.com/auth/my-account/help).

העלות מבוססת על מספר הדפים שהוחזרו, בתעריף של `1 קרדיט לכל 1000` דפים שהוחזרו, עם מינימום של `1`.

נקודת קצה זו מחזירה את כל הדפים בתשובה אחת, ללא עימוד. אם אתה זקוק למספרי תגובות עבור דפים רבים, למשל כדי להציג אותם ברשימת מאמרים, השתמש במקום זאת ב
[נקודת הקצה לספירת תגובות בכמות גדולה](/guide-comment-count-widgets.html#comment-count-apis): היא מחזירה את הספירות עבור עד 2,000 ערכי `urlId` בקריאה אחת ואינה צורכת קרדיטים של API.

[inline-code-attrs-start title = 'דוגמת cURL לדפים'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת הדפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת הדפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### טיפ שימושי

ה-API של `Comment` דורש `urlId`. תוכל לקרוא קודם ל-API של `Pages`, כדי לראות כיצד נראים ערכי ה-`urlId` הזמינים לך.