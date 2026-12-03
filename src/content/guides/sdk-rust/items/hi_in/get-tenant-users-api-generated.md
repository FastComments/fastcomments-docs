## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| skip | f64 | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetTenantUsersResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_users_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_tenant_users उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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