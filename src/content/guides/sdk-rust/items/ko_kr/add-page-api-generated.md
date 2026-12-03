## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| create_api_page_data | models::CreateApiPageData | 예 |  |

## 응답

반환값: [`AddPageApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/add_page_api_response.rs)

## 예제

[inline-code-attrs-start title = 'add_page 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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