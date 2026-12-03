## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| id | String | Oui |  |

## Réponse

Retourne : [`GetTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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

println!("Nom du tenant : {}", tenant.name.unwrap_or_default());
println!("Statut : {}", status.unwrap_or_default());
[inline-code-end]