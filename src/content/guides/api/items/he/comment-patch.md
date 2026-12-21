[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

נקודת קצה זו של ה-API מספקת את היכולת לעדכן תגובה בודדת.

הערות:

- ניתן להשתמש ב-API זה כדי לעדכן את ווידג'ט התגובות "בזמן אמת" אם רוצים (הדבר מגדיל את `creditsCost` הבסיסי מ-`1` ל-`2`).
  - הדבר יכול להפוך העברת תגובות בין דפים ל"חיה" (על ידי שינוי `urlId`).
  - העברות עולות `2` קרדיטים נוספים מכיוון שהדפים מחושבים מראש והדבר דורש משאבי CPU רבים.
- בניגוד ל-API של יצירה, API זה לא ייצור באופן אוטומטי אובייקטי משתמש במערכת שלנו אם מסופקת כתובת אימייל.
- תגובות המעודכנות דרך API זה עדיין יכולות להיבדק לספאם אם רוצים.
- תצורה כגון אורך תגובה מקסימלי, אם הוגדרה דרך דף הניהול של כללי התאמה אישית, תחול כאן.
- כדי לאפשר למשתמשים לעדכן את טקסט התגובה שלהם, ניתן פשוט לציין `comment` בגוף הבקשה. אנו נייצר את `commentHTML` המתקבל.
  - אם מגדירים גם `comment` וגם `commentHTML`, לא נייצר את ה-HTML באופן אוטומטי.
  - אם המשתמש מוסיף אזכורים או האשטגים בטקסט החדש שלו, הם עדיין יעובדו כמו ב-API של `POST`.
- בעת עדכון `commenterEmail` בתגובה, מומלץ לציין גם `userId`. אחרת, עליכם לוודא שהמשתמש עם האימייל הזה שייך לטננט שלכם, או שהבקשה תיכשל.
- אם התגובה המיועדת נעולה (`isLocked: true`), הבקשה תידחה עם `code: 'locked'`. פתחו את התגובה קודם, עדכנו אותה, ולאחר מכן נעלו אותה שוב אם רוצים.


[inline-code-attrs-start title = 'דוגמת cURL מינימלית ל-PATCH של תגובה'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת PATCH לתגובה'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** The user doing the update. If desired can be used to check that they can edit the comment.  **/
    contextUserId?: string
	/** Should we check if the new comment looks like spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת PATCH לתגובה'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]