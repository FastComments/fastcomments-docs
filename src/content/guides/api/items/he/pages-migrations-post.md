[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

הנתיב הזה מעביר תגובות ודפים מ-`urlId` או דומיין אחד לאחר, בדיוק כמו [כלי העברת הדומיינים](/guide-migrations.html#migrating-domains) בלוח הבקרה. ניתן לשלוח עד 100 העברות בכל בקשה. הן מתבצעות לפי הסדר שניתן, כך שהעברה מ-`a` ל-`b` ואחריה מ-`b` ל-`c` תעבוד.

לכל העברה יש `type`:

- `urlId` מעביר את הדף שה-`urlId` שלו זהה בדיוק ל-`from`. `post-1` אינו תואם ל-`post-10`.
- `domain` מבצע חיפוש והחלפה של `from` בתוך כל `urlId` ו-`url`, ומעדכן את ה-`domain` של כל תגובה. שני הערכים חייבים להיות דומיין, כמו `old.example.com`.

התגובות, הדף, תגובות הדף (reacts), ההצבעות, ההתראות והמינויים – הכול עובר. אם כבר קיים דף ב-`to`, שני הדפים ממוזגים.

ההעברה מתבצעת כעבודת אצווה (batch job). התשובה מכילה `batchJobId`. יש לבצע polling ל-[`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) כדי לעקוב אחר ההתקדמות. לאחר השלמת העבודה, יש תוצאה לכל העברה, וכן `undoId` שניתן להעביר ל-[`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) בתוך 90 יום.

הבקשה מאומתת לפני שמשהו נכנס לתור. אם העברה כלשהי אינה תקפה, כל הבקשה נכשלת עם `422` ושום דבר לא מתבצע.

הכנסת העברה לתור אינה עולה כלום. כשהעבודה מסתיימת, העלות היא קרדיט `1` לכל `1000` תגובות שהועברו, עם מינימום של `1`.

[inline-code-attrs-start title = 'דוגמת cURL להעברת דפים'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת העברת דפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** מתבצעות לפי הסדר שניתן. לכל היותר 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** לכל היותר 1000 תווים. רווחים בתחילה ובסוף מוסרים. **/
    from: string
    /** חייב להיות שונה מ-"from". לכל היותר 1000 תווים. **/
    to: string
    /** "urlId" מתאים רק ל-urlId המדויק. "domain" מבצע חיפוש והחלפה של הערך בתוך כל urlId ו-url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת העברת דפים'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** נכלל במקרה של כישלון. עבור invalid-migration, מציין את האינדקס של ההעברה הראשונה הלא תקפה. **/
    reason?: string
    /** יש להעביר ל-GET /api/v1/batch-jobs/:id לצורך התקדמות ותוצאה. **/
    batchJobId?: string
}
[inline-code-end]

#### הערות

- עבודות של טננט אחד מתבצעות אחת בכל פעם, הישנות ראשונה. העברה שנייה ממתינה לסיום הראשונה.
- `PATCH /api/v1/pages/:id` עם `urlId` חדש משנה רק את הדף, לא את התגובות שלו. השתמשו בנתיב הזה כדי להעביר את התגובות של דף.