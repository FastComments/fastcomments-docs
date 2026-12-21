[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

מפרט את ההצבעות הבודדות שמאחורי הספירות של סקר אחד, מהישן לחדש. קרדיט אחד לכל 100 הצבעות שמוחזרות.

סקר שייך לתגובה, ולכן ההצבעות נקראות סקר אחד בכל פעם ו-`commentId` הוא שדה חובה. ניתן לצמצם עוד יותר
באמצעות `voterId` כדי לבדוק כיצד אדם מסוים הצביע, או באמצעות `optionId` כדי לרשום את כל מי שבחר באפשרות מסוימת.

מוחזרות לכל היותר 1000 הצבעות בכל קריאה. השתמשו ב-`skip` כדי לדפדף בין דפים נוספים.

הגדרת ה-`privacy` של הסקר נשמרת: לא ניתן לקרוא את ההצבעות בסקר אנונימי, והבקשה נכשלת
עם `poll-anonymous`. ראו את מבנה ה-`PollVote` לפרטים נוספים.

[inline-code-attrs-start title = 'דוגמת cURL ל-PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובה של PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### ספירת הצבעות לפי אפשרות

אינכם צריכים לחבר את המספרים האלה כדי לקבל את התוצאות - הסקר מכיל ספירות משלו. קראו את הסקר באמצעות
`GET /api/v1/polls/:commentId` במקום זאת, והשתמשו ב-API הזה כאשר אתם צריכים לדעת מי הצביע.

### כל סקר בעמוד

אין רשימת הצבעות ברמת העמוד. כדי לדווח על עמוד שלם, הביאו את התגובות שלו באמצעות
`GET /api/v1/comments`, שמחזיר את הסקר של כל תגובה ואת הספירות שלו, ולאחר מכן קראו את ההצבעות עבור
הסקרים שמעניינים אתכם.