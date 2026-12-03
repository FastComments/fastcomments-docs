## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| create_tenant_body | models::CreateTenantBody | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreateTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_tenant_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateTenantBody {
    domain: Some("support.acme-corp.com".to_string()),
    domain_config: Some(models::ApiDomainConfiguration {
        primary_domain: Some("support.acme-corp.com".to_string()),
        secure_domain: Some("support.acme-corp.com".to_string()),
    }),
    original_domain: Some("myshop.store".to_string()),
    company_name: Some("Acme Corp".to_string()),
    email: Some("admin@acme-corp.com".to_string()),
    sso_default: Some(true),
    imported_site_type: Some(models::ImportedSiteType::Disqus),
    billing_info: Some(models::BillingInfo {
        address: Some("1200 Market St".to_string()),
        city: Some("San Francisco".to_string()),
        country: Some("US".to_string()),
    }),
};

let params = CreateTenantParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_tenant_body: body,
};

let response: CreateTenantResponse = create_tenant(&configuration, params).await?;
println!("Created tenant: {}", response.tenant_id);
[inline-code-end]