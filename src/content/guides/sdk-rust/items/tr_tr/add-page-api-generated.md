## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| create_api_page_data | models::CreateApiPageData | Evet |  |

## Yanıt

Döndürür: [`AddPageApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/add_page_api_response.rs)

## Örnek

[inline-code-attrs-start title = 'add_page Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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