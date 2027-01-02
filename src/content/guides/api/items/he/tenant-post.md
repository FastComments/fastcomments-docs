[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

מסלול זה מאפשר הוספת `Tenant` בודד.

יצירת `Tenant` כפופה למגבלות הבאות:

- נדרש `name`.
- נדרש `domainConfiguration`.
- אסור לספק את הערכים הבאים בעת יצירת `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- ה-`signUpDate` אינו יכול להיות בעתיד.
- ה-`name` אינו יכול להיות ארוך מ-`200 characters`.
- ה-`email` אינו יכול להיות ארוך מ-`300 characters`.
- ה-`email` חייב להיות ייחודי בכל ה-tenants של FastComments.com.
- לא ניתן ליצור tenants אם ל-tenant האב אין `TenantPackage` תקף מוגדר.
  - אם ה-tenant שלך נוצר דרך FastComments.com, זה לא אמור להיות בעיה.
- לא ניתן ליצור יותר tenants מהמספר המוגדר תחת `maxWhiteLabeledTenants` בחבילה שלך.
- עליך לציין את פרמטר השאילתה `tenantId`, שהוא המזהה של `parent tenant` שלך עם white labeling מופעל.
- `allowedExtensionScripts` ו-`allowedExtensionDomains` לא יכולים להכיל יותר מ-`100` רשומות כל אחד.
- כל `uri` ב-`allowedExtensionScripts` חייב להיות כתובת `https` מלאה של סקריפט.
- כל `uri` ב-`allowedExtensionDomains` חייב להיות דומיין. לא מתקבלים wildcards ו-CDNs ציבוריים. ראה <a href="/guide-extensions.html#where-extensions-can-load-from">מאיפה אפשר לטעון הרחבות</a>.

אנו יכולים ליצור `Tenant` עם מספר פרמטרים בלבד:

[inline-code-attrs-start title = 'דוגמת cURL ליצירת Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Some Name",
	"email": "someone@someone.com",
    "domainConfiguration": [ { "domain": "somedomain.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת יצירת Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת יצירת Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // We return the complete created tenant on success.
}
[inline-code-end]