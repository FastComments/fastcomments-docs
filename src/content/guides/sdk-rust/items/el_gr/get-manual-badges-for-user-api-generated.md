## Παράμετροι

| Όνομα | Τύπος | Απαραίτητο | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| badges_user_id | String | Όχι |  |
| comment_id | String | Όχι |  |
| sso | String | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_user_manual_badges_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_manual_badges_for_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_manual_badges(
    configuration: &configuration::Configuration,
) -> Result<(), Error> {
    let params = GetManualBadgesForUserParams {
        tenant_id: String::from("63e1f2c8a1b9d4e5f6a7b8c9"),
        badges_user_id: Some(String::from("user-48210")),
        comment_id: Some(String::from("comment_9f8e7d6c")),
        sso: Some(String::from("3f8b1a2c9d4e")),
    };

    let response: GetUserManualBadgesResponse =
        get_manual_badges_for_user(configuration, params).await?;

    for badge in &response.badges {
        println!("badge: {}", badge.id);
    }

    Ok(())
}
[inline-code-end]