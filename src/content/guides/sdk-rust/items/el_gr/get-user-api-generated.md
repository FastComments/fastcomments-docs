## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_user_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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