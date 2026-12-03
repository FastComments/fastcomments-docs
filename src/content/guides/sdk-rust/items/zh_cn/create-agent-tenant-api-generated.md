为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口无需 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人工用户：在其登录 FastComments 的状态下打开该链接，即可将该账户绑定到其名下。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，该账户受标准试用限制。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | 是 |  |

## 响应

返回：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## 示例

[inline-code-attrs-start title = 'create_agent_tenant 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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