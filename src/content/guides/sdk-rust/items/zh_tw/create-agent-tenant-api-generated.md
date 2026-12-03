為 AI 代理建立新的試用帳戶，無需人工註冊。呼叫此功能不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該 URL，即可將帳戶附加至該使用者。未認領的帳戶及其金鑰將在建立後 72 小時被刪除。在認領之前，該帳戶受標準試用限制約束。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | 是 |  |

## 回應

回傳：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## 範例

[inline-code-attrs-start title = 'create_agent_tenant 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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