[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

יש לאחזר הצבעות לפי `urlId`.

העלות מבוססת על מספר ההצבעות שמוחזרות, בתעריף של `1 קרדיט לכל 1000` הצבעות שמוחזרות, עם מינימום של `1`.

### סוגי הצבעות

קיימים שלושה סוגי הצבעות:

- הצבעות מאומתות, המיושמות על התגובה המתאימה. ניתן ליצור אותן באמצעות ה-API הזה.
- הצבעות מאומתות שהן **ממתינות** לאימות, ולכן עדיין לא מיושמות על התגובה. אלו נוצרות כאשר משתמש משתמש במנגנון *login to vote* של FastComments.com.
- הצבעות אנונימיות, המיושמות על התגובה המתאימה. אלו נוצרות יחד עם תגובות אנונימיות.

הן מוחזרות ברשימות נפרדות ב-API כדי להפחית בלבול.

[inline-code-attrs-start title = 'דוגמת cURL להצבעות'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת הצבעות'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת הצבעות'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    /** הצבעות מורשות ומאומתות, המיושמות על התגובות המתאימות להן. **/
    appliedAuthorizedVotes: Vote[]
    /** הצבעות אנונימיות, המיושמות על התגובות המתאימות להן. **/
    appliedAnonymousVotes: Vote[]
    /** הצבעות הממתינות לאימות, שטרם מיושמות על התגובות המתאימות להן. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### הערות לגבי הצבעות אנונימיות

שימו לב שהצבעות אנונימיות שנוצרו באמצעות ה-API הזה יופיעו ברשימה `appliedAuthorizedVotes`. הן נחשבות מורשות מכיוון שנוצרו באמצעות ה-API עם מפתח API.

המבנה `appliedAnonymousVotes` מיועד להצבעות שנוצרו ללא אימייל, מפתח API וכדומה.