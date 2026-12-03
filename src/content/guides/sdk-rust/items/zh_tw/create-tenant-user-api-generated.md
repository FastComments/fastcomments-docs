## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| create_tenant_user_body | models::CreateTenantUserBody | 是 |  |

## 回應

回傳:[`CreateTenantUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_tenant_user_response.rs)

## 範例

[inline-code-attrs-start title = 'create_tenant_user 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let body = models::CreateTenantUserBody {
    username: Some(String::from("jane.doe")),
    email: Some(String::from("jane.doe@acme-corp.com")),
    password: Some(String::from("S3cureP@ss!")),
    display_name: Some(String::from("Jane Doe")),
    role: Some(String::from("admin")),
    notes: Some(String::from("Site administrator account")),
};

let params = CreateTenantUserParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_tenant_user_body: body,
};

match create_tenant_user(&configuration, params).await {
    Ok(response) => {
        if let Some(user) = response.user {
            println!("Created user: {}", user.id);
        }
    }
    Err(error) => {
        eprintln!("Failed to create tenant user: {}", error);
    }
}
[inline-code-end]