## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| user_id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`ApiGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_progress_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_user_badge_progress_by_user_id'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetUserBadgeProgressByUserIdParams {
    tenant_id: String::from("acme-corp-tenant"),
    user_id: String::from("user-9f8b7c6d"),
};

let badge_progress = get_user_badge_progress_by_user_id(&configuration, params).await?;

if let Some(progress) = badge_progress.badge_progress {
    for (badge_id, progress) in progress {
        println!("Badge: {} - Points: {}", badge_id, progress.points);
    }
}
[inline-code-end]