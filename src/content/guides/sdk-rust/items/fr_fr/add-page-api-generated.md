## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| create_api_page_data | models::CreateApiPageData | Oui |  |

## Réponse

Retourne : [`AddPageApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/add_page_api_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple add_page'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = AddPageParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_api_page_data: models::CreateApiPageData {
        url: "https://acme-corp.com/blog/rust-async-patterns".to_string(),
        page_id: Some("blog/rust-async-patterns".to_string()),
        title: Some("Rust Async Patterns in Production".to_string()),
        description: Some("A deep dive into async Rust patterns".to_string()),
    },
};

let response = add_page(&configuration, params).await?;
println!("Created page: {:?}", response.page);
[inline-code-end]