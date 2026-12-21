[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

API זה משתמש בעימוד, המסופק באמצעות הפרמטרים `skip`, `limit`, `before` ו-`after`. AuditLogs מוחזרים בדפים של `1000` כברירת מחדל, עד `limit` מקסימלי של `10000`, ממוינים לפי `when` ו-`id`. הדפים גדולים מכיוון שנקודת קצה זו בדרך כלל משמשת להוצאת היסטוריה ולא לדפדוף אינטראקטיבי בה.

כל `100` יומנים שמוחזרים עולים בעלות של `1` קרדיט.

כברירת מחדל, תקבלו רשימה עם **הפריטים החדשים ביותר ראשונים**. כך תוכלו לבצע polling החל מ-`skip=0`, ולעמד עד שתמצאו את הרשומה האחרונה שצרכתם.

לחלופין, תוכלו למיין מהישן לחדש, ולעמד עד שאין עוד רשומות.

מיון ניתן לביצוע על ידי הגדרת `order` ל-`ASC` או ל-`DESC`. ברירת המחדל היא `DESC`.

שאילתה לפי תאריך אפשרית באמצעות `before` ו-`after` כחותמות זמן עם מילישניות. `before` ו-`after` אינם כוללניים, וניתן להשתמש בכל אחד מהם בנפרד.

## מציאת מה קרה לאדם מסוים

כל אירוע מתעד מי ביצע אותו (`username`, `userId`, `ip`) ו, בנפרד, על מה הוא בוצע. `targetLabel` הוא תווית קריאה לאדם עבור אותו אובייקט, למשל `jsmith (jsmith@example.com)`, ו-`targetId` הוא המזהה שלו. השתמשו ב-`target` להתאמת תת-מחרוזת לא תלוית רישיות על התווית כאשר אתם יודעים שם או אימייל של אדם אך לא את המזהה שלו.

מחיקות לוכדות את התווית בזמן האירוע, כך שניתן עדיין לזהות משתמש או מנחה שהוסרו גם לאחר שהרשומה המקורית נעלמה.

## טננטים מנוהלים

אם הטננט שלכם מנהל טננטים אחרים, הגדירו `includeManagedTenants=true` כדי לקבל אירועים מהטננט שלכם ומכל טננט שהוא מנהל בתגובה אחת. ה-`tenantId` של כל יומן שמוחזר מציין מאיזה טננט הוא הגיע.

[inline-code-attrs-start title = 'דוגמת cURL ל-AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** מקסימום 10000. ברירת מחדל 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** רק אירועים שבוצעו על ידי שם משתמש זה. **/
    username?: string
    /** רק אירועים מכתובת IP זו. **/
    ip?: string
    /** רק אירועים מסוג זה. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** רק אירועים עבור משאב זה, למשל User או Moderator. **/
    resourceName?: string
    /** רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה. **/
    targetId?: string
    /** התאמת תת-מחרוזת לא תלוית רישיות על התווית של האובייקט המושפע. **/
    target?: string
    /** החזר גם אירועים מטננטים שטננט זה מנהל. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תגובת AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    /** היומנים! **/
    auditLogs: AuditLog[]
}
[inline-code-end]