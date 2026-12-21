[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

מסלול זה מבטל כל העברה (migration) שבוצעה במשימה אחת של [`POST /api/v1/pages/migrations`](#pages-migrations-post). יש לקבל את ה-`undoId` ממשימת ההעברה שהסתיימה באמצעות [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). ניתן להשתמש ב-`undoId` במשך 90 יום, ורק פעם אחת.

הביטול פועל כמשימת אצווה (batch job), בדיוק כמו ההעברה, והתשובה מכילה את ה-`batchJobId` שלה. לאחר שהמשימה מסתיימת, ה-`pageMigrationUndoResult` שלה מדווח:

- `restored`: רשומות שהוחזרו לערכיהן מלפני ההעברה.
- `skipped`: רשומות שלא נגעו בהן מכיוון שהשתנו לאחר ההעברה, או שכבר לא קיימות. עריכה מאוחרת לעולם לא נדרסת.
- `notRestorable`: רשומות שההעברה מחקה בעת מיזוג שני דפים, או בעת הסרת תגובות כפולות לדף. אלה לא ניתנות לשחזור.

ההעברות מבוטלות מהחדשה לישנה, ולכן שרשרת כמו `a` ל-`b` ולאחר מכן `b` ל-`c` מתפרקת חזרה ל-`a`. משימת העברה שנכשלה באמצע הדרך עדיין ניתנת לביטול, מה שמבטל את השינויים שביצעה לפני הכישלון.

הוספת ביטול לתור לא עולה דבר. כאשר המשימה מסתיימת, העלות היא `1` קרדיט לכל `1000` רשומות ששוחזרו, במינימום של `1`.

[inline-code-attrs-start title = 'דוגמת cURL לביטול העברות דפים'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת לביטול העברות דפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובה לביטול העברות דפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Included on failure.
     * undo-not-found (404): no migration has this undoId, or it is older than 90 days.
     * already-undone (409) and undo-in-progress (409): the migration has been undone, or an undo of it is queued or running.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Included on failure. **/
    reason?: string
    /** Pass to GET /api/v1/batch-jobs/:id for progress and the result. **/
    batchJobId?: string
}
[inline-code-end]