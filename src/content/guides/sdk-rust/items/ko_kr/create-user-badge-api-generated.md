## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| create_user_badge_params | models::CreateUserBadgeParams | 예 |  |

## 응답

반환값: [`ApiCreateUserBadgeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_create_user_badge_response.rs)

## 예제

[inline-code-attrs-start title = 'create_user_badge 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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