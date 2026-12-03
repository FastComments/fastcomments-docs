## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| id | String | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetModeratorResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderator_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_moderator उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetModeratorParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "moderator-123456".to_string(),
};

let moderator_response = get_moderator(&configuration, params).await?;

if let Some(status) = moderator_response.status {
    if status == "success" {
        println!(
            "Fetched moderator: {:?}",
            moderator_response.moderator
        );
    }
}
[inline-code-end]