## Parametri

| Naziv | Vrsta | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| id | String | Da |  |
| update_apisso_user_data | models::UpdateApissoUserData | Da |  |
| update_comments | bool | Ne |  |

## Odgovor

Vraća: [`PatchSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/patch_sso_user_api_response.rs)

## Primjer

[inline-code-attrs-start title = 'patch_sso_user primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PatchSsoUserParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "user-84293".to_string(),
    update_apisso_user_data: models::UpdateApissoUserData {
        username: Some("jane.doe".to_string()),
        email: Some("jane.doe@acmecorp.com".to_string()),
        avatar_url: Some("https://cdn.acmecorp.com/avatars/janedoe.png".to_string()),
        display_name: Some("Jane Doe".to_string()),
    },
    update_comments: Some(true),
};

let response: PatchSsoUserApiResponse = patch_sso_user(&configuration, params).await?;

println!("Ažurirani SSO korisnik: {:?}", response);
[inline-code-end]