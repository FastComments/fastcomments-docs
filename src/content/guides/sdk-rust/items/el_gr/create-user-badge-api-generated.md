## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| create_user_badge_params | models::CreateUserBadgeParams | Ναι |  |

## Απάντηση

Επιστρέφει: [`ApiCreateUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_create_user_badge_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_user_badge'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreateUserBadgeParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_user_badge_params: models::CreateUserBadgeParams {
        badge_id: "top-contributor".to_string(),
        user_id: "user-8f3a2b".to_string(),
        notify_user: Some(true),
    },
};

let response = create_user_badge(&configuration, params).await?;

println!("Badge created: {:?}", response);
[inline-code-end]