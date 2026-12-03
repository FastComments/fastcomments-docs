## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| skip | f64 | Non |  |

## Réponse

Renvoie : [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_users_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_tenant_users'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_tenant_users() {
    let configuration = configuration::Configuration::default();

    let params = GetTenantUsersParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0.0),
    };

    let response: GetTenantUsersResponse = get_tenant_users(&configuration, params).await?;

    if let Some(users) = response.users {
        for user in users.iter() {
            println!("Tenant user: {} ({})", user.name, user.email);
        }
    }
}
[inline-code-end]