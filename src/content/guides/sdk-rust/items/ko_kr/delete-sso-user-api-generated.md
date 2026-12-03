## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |
| delete_comments | bool | 아니요 |  |
| comment_delete_mode | String | 아니요 |  |

## 응답

반환값: [`DeleteSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_sso_user_api_response.rs)

## 예제

[inline-code-attrs-start title = 'delete_sso_user 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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