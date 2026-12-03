יוצר חשבון ניסיון חדש עבור סוכן AI ללא הרשמה אנושית. אין צורך במפתח API כדי לקרוא לפונקציה זו.

התשובה מכילה את מזהה הטננט, מפתח API שעובד מיד מול ה-REST API ושרת ה-MCP, וכתובת URL לתביעה. מסרו את כתובת ה-URL לתביעה לאדם שעבורו אתם עובדים: פתיחתה בזמן שמחוברים ל-FastComments מקשרת את החשבון אליו. חשבונות שלא נתבעו, והמפתחות שלהם, נמחקים 72 שעות לאחר היצירה. עד לתביעה, לחשבון יש את מגבלות הניסיון הרגילות.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | לא |  |

## תשובה

מחזיר: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createAgentTenant(
  createAgentTenantBody = CreateAgentTenantBody(
    tenantName = "acme-corp",
    adminEmail = "admin@acmecorp.com"
  )
)

if response.isSome:
  let tenant = response.get()
  echo "Tenant created: ", tenant.repr
else:
  echo "Failed to create tenant: ", httpResponse.status
[inline-code-end]