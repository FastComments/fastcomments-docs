## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| id | String | Да |  |

## Отговор

Връща: [`GetTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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