Создаёт новую пробную учётную запись для ИИ-агента без участия человека. Для вызова этого метода API-ключ не требуется.

Ответ содержит идентификатор тенанта, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для подтверждения (claim URL). Передайте claim URL человеку, на которого вы работаете: открыв его, будучи залогиненным в FastComments, он привяжет учётную запись к себе. Неподтверждённые учётные записи и их ключи удаляются через 72 часа после создания. До подтверждения на учётную запись действуют стандартные ограничения пробного периода.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Да |  |

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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