## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| id | String | Да |  |
| update_tenant_body | models::UpdateTenantBody | Да |  |

## Отговор

Връща: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за update_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let update_tenant_body = models::UpdateTenantBody {
    billing_info: Some(models::BillingInfo {
        company_name: Some("Acme Corporation".to_string()),
        email: Some("billing@acme-corp.com".to_string()),
        ..Default::default()
    }),
    domain: Some(models::ApiDomainConfiguration {
        domain: "comments.acme-corp.com".to_string(),
        ssl_configured: Some(true),
    }),
    imported_site_type: Some(models::ImportedSiteType::WordPress),
    name: Some("Acme Corp Blog".to_string()),
};

let params = UpdateTenantParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "5a3f8c2e9b1e4.29384756".to_string(),
    update_tenant_body,
};

let response = update_tenant(&configuration, params).await?;
println!("Tenant updated: {}", response.status);
[inline-code-end]