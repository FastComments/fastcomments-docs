## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_response.rs)

## 예제

[inline-code-attrs-start title = 'get_tenant 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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