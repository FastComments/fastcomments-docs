Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикването.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и MCP сървъра, и URL за претендиране. Дайте URL за претендиране на човека, за когото работите: отварянето му, докато сте влезли в FastComments, свързва акаунта с него. Непретендирани акаунти и техните ключове се изтриват 72 часа след създаването. До претендиране акаунтът има стандартните пробни ограничения.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Да |  |

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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