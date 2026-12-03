## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |

## Antwort

Gibt zurück: [`GetPagesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_pages_api_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_pages Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPagesParams {
    tenant_id: String::from("acme-corp-tenant"),
};

let response: GetPagesApiResponse = get_pages(&configuration, params).await?;

for page in response.pages {
    println!("Page URL: {}", page.url);
    println!("Total Comments: {}", page.total_comment_count);
}
[inline-code-end]