## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| id | String | Oui |  |
| update_apisso_user_data | models::UpdateApissoUserData | Oui |  |
| update_comments | bool | Non |  |

## Réponse

Renvoie : [`PatchSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/patch_sso_user_api_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple patch_sso_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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

println!("Utilisateur SSO mis à jour : {:?}", response);
[inline-code-end]