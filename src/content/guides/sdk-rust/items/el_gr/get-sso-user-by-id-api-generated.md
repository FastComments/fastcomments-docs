## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetSsoUserByIdApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_sso_user_by_id_api_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_sso_user_by_id'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_sso_user() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetSsoUserByIdParams {
        tenant_id: "acme-corp-tenant".to_string(),
        id: "user-550e8400-e29b-41d4-a716-446655440000".to_string(),
    };

    let response: GetSsoUserByIdApiResponse =
        get_sso_user_by_id(&configuration, params).await?;

    if let Some(sso_user) = response.sso_user {
        println!("SSO user ID: {}", sso_user.id.unwrap_or_default());
    }

    Ok(())
}
[inline-code-end]