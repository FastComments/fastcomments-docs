Створює новий пробний обліковий запис для AI-агента без реєстрації людиною. Для виклику не потрібен API-ключ.

Відповідь містить ідентифікатор орендаря (tenant id), API-ключ, який одразу працює з REST API та
MCP-сервером, і URL для привласнення облікового запису. Передайте цей URL людині, на яку ви працюєте: відкриття його,
будучи залогіненим у FastComments, прив'язує обліковий запис до неї. Непривласнені облікові записи та їхні ключі
видаляються через 72 години після створення. До привласнення обліковий запис має стандартні обмеження пробного періоду.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Так |  |

## Відповідь

Повертає: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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