किसी पेज के लिए कस्टम रिएक्ट काउंट्स, वैकल्पिक रूप से उन उपयोगकर्ताओं के साथ जिन्होंने रिएक्ट किया।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| include_user_info | models::PageReactIncludeUserInfo | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPageReactsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_reacts_api_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_page_reacts उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPageReactsParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/announcements"),
    include_user_info: Some(models::PageReactIncludeUserInfo::True),
};

let response = get_page_reacts(&configuration, params).await?;

println!(
    "Total reacts: {}",
    response
        .page_reacts
        .as_ref()
        .map(|r| r.total_count.unwrap_or(0))
        .unwrap_or(0)
);
[inline-code-end]