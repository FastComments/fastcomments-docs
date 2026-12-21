[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

מסלול זה מאפשר הסרה של משתמש SSO בודד לפי המזהה שלו.

שימו לב שטעינה מחדש של ווידג'ט התגובות עם payload עבור משתמש זה תיצור את המשתמש מחדש בצורה חלקה.

מחיקת התגובות של המשתמש אפשרית באמצעות פרמטר השאילתה `deleteComments`. שימו לב שאם ערכו true:

1. כל התגובות של המשתמש יימחקו בזמן אמת.
2. כל התגובות ה__צאצאות__ (שהפכו כעת ליתומות) יימחקו או יוסרו מזיהוי בהתאם להגדרות העמוד המשויך לכל תגובה. לדוגמה, אם מצב מחיקת השרשור הוא "anonymize", התשובות יישארו, והתגובות של המשתמש יוסרו מזיהוי. הדבר חל רק כאשר `commentDeleteMode` הוא `Remove` (ערך ברירת המחדל).
3. ה-`creditsCost` הופך ל-`2`.

### תגובות אנונימיות

ניתן לשמור על התגובות של המשתמש אך להסיר מהן זיהוי על ידי הגדרת `commentDeleteMode=1`.

אם התגובות של המשתמש הוסרו מזיהוי, הערכים הבאים יוגדרו כ-null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` ו-`isDeletedUser` יוגדרו כ-`true`.

בעת הצגה, הווידג'ט ישתמש ב-`DELETED_USER_PLACEHOLDER` (ברירת מחדל: "[deleted]") עבור שם המשתמש וב-`DELETED_CONTENT_PLACEHOLDER` עבור התגובה. ניתן להתאים אישית אלה באמצעות ממשק ההתאמה האישית של הווידג'ט.

### דוגמאות

[inline-code-attrs-start title = 'דוגמת cURL להסרת SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת הסרת SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת הסרת SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]