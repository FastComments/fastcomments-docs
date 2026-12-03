## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| create_tenant_user_body | models::CreateTenantUserBody | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreateTenantUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_tenant_user_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_tenant_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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