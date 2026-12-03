## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPagesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_pages_api_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_pages उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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