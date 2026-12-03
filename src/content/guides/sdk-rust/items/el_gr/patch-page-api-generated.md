## Παράμετροι

| Όνομα | Τύπος | Απαραίτητο | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| id | String | Ναι |  |
| update_api_page_data | models::UpdateApiPageData | Ναι |  |

## Απάντηση

Επιστρέφει: [`PatchPageApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/patch_page_api_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα patch_page'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let update_data = models::UpdateApiPageData {
    url: Some("news/article/rust-1-75-release".to_string()),
    title: Some("Rust 1.75 Release Highlights".to_string()),
};

let params = PatchPageParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "page_5f8a1c2d3e4b".to_string(),
    update_api_page_data: update_data,
};

let response: PatchPageApiResponse = patch_page(&configuration, params).await?;

println!("Page updated: {:?}", response);
[inline-code-end]