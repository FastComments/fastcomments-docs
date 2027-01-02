[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

נקודת קצה זו של ה-API מספקת את היכולת לעדכן `Tenant` לפי `id`.

עדכון של `Tenant` כפוף למגבלות הבאות:

- את הערכים הבאים לא ניתן לעדכן:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- ה-`signUpDate` לא יכול להיות בעתיד.
- ה-`name` לא יכול להיות ארוך מ-`200 characters`.
- ה-`email` לא יכול להיות ארוך מ-`300 characters`.
- ה-`email` חייב להיות ייחודי בכל הטננטים של FastComments.com.
- בעת הגדרת `billingInfoValid` ל-`true`, יש לספק את `billingInfo` באותה בקשה.
- לא ניתן לעדכן את ה-`packageId` המשויך לטננט שלכם.
- לא ניתן לעדכן את ה-`paymentFrequency` המשויך לטננט שלכם.
- `allowedExtensionScripts` ו-`allowedExtensionDomains` לא יכולים להכיל יותר מ-`100` רשומות כל אחד.
- כל `uri` ב-`allowedExtensionScripts` חייב להיות כתובת `https` מלאה של סקריפט.
- כל `uri` ב-`allowedExtensionDomains` חייב להיות דומיין. לא מתקבלים תווים כלליים (wildcards) ו-CDN ציבוריים. ראו <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

`allowedExtensionScripts` ו-`allowedExtensionDomains` מחליפים את הרשימה כולה, ולכן יש לכלול את הרשומות שברצונכם לשמר. שלחו רשימה ריקה כדי להסיר את כולן.

[inline-code-attrs-start title = 'דוגמת cURL ל-PATCH של Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'דוגמת cURL ל-PATCH של הרחבות מותרות ב-Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת PATCH של Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת PATCH של Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]