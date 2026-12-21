[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

מסלול זה מאפשר הסרה של `TenantUser` לפי מזהה.

ניתן למחוק את תגובות המשתמש באמצעות פרמטר השאילתה `deleteComments`. שימו לב שאם ערך זה הוא true:

1. כל תגובות המשתמש יימחקו בזמן אמת.
2. כל התגובות __הבנות__ (שהפכו כעת ליתומות) יימחקו או יוסרו מזיהוי המחבר בהתאם להגדרות העמוד המשויך לכל תגובה. לדוגמה, אם מצב מחיקת שרשור הוא "anonymize", התשובות יישארו, ותגובות המשתמש יוסרו מזיהוי המחבר. הדבר חל רק כאשר `commentDeleteMode` הוא `Remove` (ערך ברירת המחדל).
3. ה-`creditsCost` הופך ל-`10`.

### תגובות אנונימיות

ניתן לשמור על תגובות המשתמש אך להסיר מהן את זיהוי המחבר על ידי הגדרת `commentDeleteMode=1`.

אם תגובות המשתמש הוסרו מהן זיהוי המחבר, הערכים הבאים יוגדרו כ-null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` ו-`isDeletedUser` יוגדרו כ-`true`.

בעת הצגת התגובות, הווידג'ט ישתמש ב-`DELETED_USER_PLACEHOLDER` (ברירת מחדל: "[deleted]") עבור שם המשתמש וב-`DELETED_CONTENT_PLACEHOLDER` עבור התוכן. ניתן להתאים אישית אלה דרך ממשק התאמת הווידג'ט.

### דוגמאות

[inline-code-attrs-start title = 'דוגמת cURL להסרת TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת הסרת TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת הסרת TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]