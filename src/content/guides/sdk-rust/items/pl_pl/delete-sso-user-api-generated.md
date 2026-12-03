## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| id | String | Tak |  |
| delete_comments | bool | Nie |  |
| comment_delete_mode | String | Nie |  |

## Odpowiedź

Zwraca: [`DeleteSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_sso_user_api_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład delete_sso_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeleteSsoUserParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "user-8f3a21c4".to_string(),
    delete_comments: Some(true),
    comment_delete_mode: Some("hard-delete".to_string()),
};

let response: DeleteSsoUserApiResponse = delete_sso_user(&configuration, params).await?;
println!("Deleted SSO user: {:?}", response);
[inline-code-end]