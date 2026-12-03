## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| skip | i32 | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetSsoUsersResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_sso_users_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_sso_users'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_sso_users_example() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetSsoUsersParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0),
    };

    let response: GetSsoUsersResponse = get_sso_users(&configuration, params).await?;

    for user in response.users.iter() {
        let sso_user: &ApissoUser = &user.user;
        println!("SSO user id: {} email: {}", sso_user.id, sso_user.email);
    }

    Ok(())
}
[inline-code-end]