## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |

## Response

Geeft terug: [`GetUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_user_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_user Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetUserParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("user-9f8e7d6c"),
};

let user_response: GetUserResponse = get_user(&configuration, params).await?;

if let Some(status) = &user_response.status {
    println!("API status: {:?}", status);
}

if let Some(user) = user_response.user {
    println!("Fetched user: {} ({})", user.name.unwrap_or_default(), user.email.unwrap_or_default());
}
[inline-code-end]