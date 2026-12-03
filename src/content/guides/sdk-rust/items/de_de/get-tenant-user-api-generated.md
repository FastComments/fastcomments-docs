## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |

## Antwort

Gibt zurück: [`GetTenantUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_user_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_tenant_user Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetTenantUserParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("user-8f3a2b1c"),
};

let tenant_user: GetTenantUserResponse = get_tenant_user(&configuration, params).await?;

if tenant_user.status == "success" {
    if let Some(user) = tenant_user.user {
        println!("Tenant user: {}", user.id.unwrap_or_default());
    }
}
[inline-code-end]