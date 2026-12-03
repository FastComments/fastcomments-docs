## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| badges_user_id | String | 아니요 |  |
| comment_id | String | 아니요 |  |
| sso | String | 아니요 |  |

## 응답

반환값: [`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_user_manual_badges_response.rs)

## 예제

[inline-code-attrs-start title = 'get_manual_badges_for_user 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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