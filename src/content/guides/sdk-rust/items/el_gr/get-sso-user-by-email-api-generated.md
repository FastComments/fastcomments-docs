## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| email | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetSsoUserByEmailApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_sso_user_by_email_api_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_sso_user_by_email'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_sso_user_demo() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetSsoUserByEmailParams {
        tenant_id: "acme-corp-tenant".to_string(),
        email: "jane.doe@acmecorp.com".to_string(),
    };

    let response: GetSsoUserByEmailApiResponse =
        get_sso_user_by_email(&configuration, params).await?;

    if let Some(sso_user) = response.sso_user {
        println!(
            "SSO user {} has email {}",
            sso_user.id.unwrap_or_default(),
            sso_user.email.unwrap_or_default()
        );
    }

    Ok(())
}
[inline-code-end]