## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| id | String | Oui |  |

## Réponse

Retourne : [`ApiGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_progress_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple de get_user_badge_progress_by_id'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_badge_progress() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetUserBadgeProgressByIdParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("user_9f2a7c"),
    };

    let response: ApiGetUserBadgeProgressResponse =
        get_user_badge_progress_by_id(&configuration, params).await?;

    if let Some(badge_progress) = &response.badge_progress {
        println!("Badge progress: {:?}", badge_progress);
    }

    Ok(())
}
[inline-code-end]