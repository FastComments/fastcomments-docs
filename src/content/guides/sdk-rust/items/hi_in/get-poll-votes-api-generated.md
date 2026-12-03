एक पोल की गिनती के पीछे के अलग-अलग वोट, सबसे पुराने पहले।

एक पोल एक कमेंट से संबंधित होता है, इसलिए वोट हमेशा एक बार में एक पोल के लिए पढ़े जाते हैं - commentId आवश्यक है। इससे हर क्वेरी कलेक्शन में पहले से मौजूद इंडेक्स का उपयोग करती रहती है।

यह पोल की गोपनीयता का पालन करता है: एक अनाम पोल के वोट नहीं पढ़े जा सकते (poll-anonymous), यहाँ या id द्वारा।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| comment_id | String | हाँ |  |
| voter_id | String | नहीं |  |
| option_id | String | नहीं |  |
| skip | i32 | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_poll_votes उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]