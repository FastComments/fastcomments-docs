The individual votes behind one poll's tallies, oldest first.

A poll belongs to a comment, so votes are always read one poll at a time - commentId is required. That
keeps every query on the indexes the collection already has.

Obeys the poll's privacy: an anonymous poll's votes cannot be read (poll-anonymous), here or by id.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| voter_id | String | No |  |
| option_id | String | No |  |
| skip | i32 | No |  |

## Response

Returns: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Example

[inline-code-attrs-start title = 'get_poll_votes Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
