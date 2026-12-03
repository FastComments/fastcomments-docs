## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |

## 回應

回傳:[`GetTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_response.rs)

## 範例

[inline-code-attrs-start title = 'get_tenant 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let tenant_id: String = String::from("acme-corp-tenant");
let site_id: String = String::from("blog-prod-001");

let params: GetTenantParams = GetTenantParams {
    tenant_id,
    id: site_id,
};

let configuration: configuration::Configuration = configuration::Configuration::default();

let tenant_response: GetTenantResponse = get_tenant(&configuration, params).await?;

let status: Option<String> = tenant_response.status;
let tenant: ApiTenant = tenant_response.tenant.unwrap();

println!("Tenant name: {}", tenant.name.unwrap_or_default());
println!("Status: {}", status.unwrap_or_default());
[inline-code-end]