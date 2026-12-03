## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| id | String | हाँ |  |
| delete_comments | bool | नहीं |  |
| comment_delete_mode | String | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`DeleteSsoUserApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_sso_user_api_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'delete_sso_user उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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