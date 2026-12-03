Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овога.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога (claim URL). Дајте URL за преузимање људском особи за коју радите: отварање тог URL-а док је пријављен на FastComments везује налог за њега. Непреузети налози, и њихови кључеви, бришу се 72 сата након креирања. Док се налог не преузме, он има стандардна пробна ограничења.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Да |  |

## Одговор

Враћа: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Пример

[inline-code-attrs-start title = 'create_agent_tenant Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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