## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_apisso_user_data | models::CreateApissoUserData | Ja |  |

## Svar

Returnerer: [`AddSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/add_sso_user_api_response.rs)

## Eksempel

[inline-code-attrs-start title = 'add_sso_user Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn create_sso_user_example() -> Result<AddSsoUserApiResponse, Error> {
    let configuration = configuration::Configuration::default();

    let sso_user_data = models::CreateApissoUserData {
        email: Some("jane.doe@acme-corp.com".to_string()),
        username: Some("jdoe".to_string()),
        avatar: Some("https://cdn.acme-corp.com/avatars/jdoe.png".to_string()),
        display_name: Some("Jane Doe".to_string()),
        verified: Some(true),
        ..Default::default()
    };

    let params = AddSsoUserParams {
        tenant_id: "acme-corp-tenant".to_string(),
        create_apisso_user_data: sso_user_data,
    };

    add_sso_user(&configuration, params).await
}
[inline-code-end]