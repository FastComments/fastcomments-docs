מי הצביע לאיזו אפשרות. סקרים אנונימיים לעולם לא מחזירים תשובה, וסקרים הפתוחים למנהלים בלבד מחזירים תשובה רק עבור מנהל או מנחה.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| comment_id | String | כן |  |
| url_id | String | לא |  |
| page | i32 | לא |  |
| search | String | לא |  |
| sso | String | לא |  |

## תשובה

מחזיר: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-get_poll_voters'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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