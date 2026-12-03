## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| skip | f64 | いいえ |  |

## レスポンス

戻り値: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_users_response.rs)

## 例

[inline-code-attrs-start title = 'get_tenant_users の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_tenant_users() {
    let configuration = configuration::Configuration::default();

    let params = GetTenantUsersParams {
        tenant_id: String::from("acme-corp-tenant"),
        skip: Some(0.0),
    };

    let response: GetTenantUsersResponse = get_tenant_users(&configuration, params).await?;

    if let Some(users) = response.users {
        for user in users.iter() {
            println!("Tenant user: {} ({})", user.name, user.email);
        }
    }
}
[inline-code-end]