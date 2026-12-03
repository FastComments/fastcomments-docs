## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| id | String | כן |  |
| delete_comments | bool | לא |  |
| comment_delete_mode | String | לא |  |

## תגובה

מחזיר: [`DeleteSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_sso_user_api_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-delete_sso_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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