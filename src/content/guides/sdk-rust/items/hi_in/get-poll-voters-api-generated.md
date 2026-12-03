किस विकल्प पर किसने वोट दिया। गुमनाम पोल कभी उत्तर नहीं देते, केवल-एडमिन पोल केवल एडमिन या मॉडरेटर के लिए उत्तर देते हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| comment_id | String | हाँ |  |
| url_id | String | नहीं |  |
| page | i32 | नहीं |  |
| search | String | नहीं |  |
| sso | String | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_poll_voters उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPollVotersParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-4f8a2b".to_string(),
    url_id: Some("news/article".to_string()),
    page: Some(1),
    search: Some("jane".to_string()),
    sso: None,
};

let voters: GetPollVoterNamesSuccessResponse = get_poll_voters(&configuration, params).await?;

for voter in voters.voters.iter() {
    println!("Voter: {}", voter.name);
}
[inline-code-end]