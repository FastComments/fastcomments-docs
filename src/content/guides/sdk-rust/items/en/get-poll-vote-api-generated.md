## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| id | String | Yes |  |

## Response

Returns: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_vote_response.rs)

## Example

[inline-code-attrs-start title = 'get_poll_vote Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_poll_vote_example() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetPollVoteParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("vote-9f8a2b3c4d5e"),
    };

    let response: GetPollVoteResponse = get_poll_vote(&configuration, params).await?;

    if let Some(vote) = response.vote {
        println!("Poll vote status: {:?}", response.status);
        println!("Poll ID: {}", vote.poll_id.unwrap_or_default());
    }

    Ok(())
}
[inline-code-end]
