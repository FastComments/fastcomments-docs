יוצר חשבון ניסיון חדש עבור סוכן AI ללא הרשמה של אדם. אין צורך במפתח API כדי לקרוא לפעולה זו.

התשובה מכילה את מזהה הטננט, מפתח API שעובד מיד מול ה-REST API ושרת ה-MCP, וכתובת URL לתביעה. מסרו את כתובת ה-URL לתביעה לאדם שעבורו אתם עובדים: פתיחתה בזמן שמחוברים ל-FastComments מקשרת את החשבון אליו. חשבונות שלא נתבעו, והמפתחות שלהם, נמחקים 72 שעות לאחר היצירה. עד לתביעה, לחשבון יש את מגבלות הניסיון הרגילות.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Yes |  |

## Response

מחזיר: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Example

[inline-code-attrs-start title = 'דוגמה ל-create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateAgentTenantBody {
    name: Some("acme-corp-support".to_string()),
    domain: Some("support.acme-corp.com".to_string()),
    plan: Some("enterprise".to_string()),
    contact_email: Some("admin@acme-corp.com".to_string()),
    status: Some(models::ApiStatus::Active),
};

let params = CreateAgentTenantParams {
    create_agent_tenant_body: body,
};

let response: CreateAgentTenantResponse = create_agent_tenant(&configuration, params).await?;

println!("Agent tenant created: {:?}", response);
[inline-code-end]