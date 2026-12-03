הקולות הבודדים מאחורי ספירות הסקר, מהישן לחדש.

סקר שייך לתגובה, ולכן קולות נקראים תמיד סקר אחד בכל פעם - commentId נדרש. זה
מבטיח שכל שאילתה תשתמש באינדקסים שהאוסף כבר מחזיק.

מכבד את פרטיות הסקר: את קולותיו של סקר אנונימי לא ניתן לקרוא (poll-anonymous), כאן או לפי מזהה.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| voter_id | String | No |  |
| option_id | String | No |  |
| skip | i32 | No |  |

## תגובה

מחזיר: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-get_poll_votes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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