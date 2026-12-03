## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |

## Response

Returns: [`GetPollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_response.rs)

## Example

[inline-code-attrs-start title = 'get_poll Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_7f3d9a2b"),
};

let poll_response = get_poll(&configuration, params).await?;

println!("Poll status: {:?}", poll_response.status);

if let Some(poll) = poll_response.poll {
    println!("Question: {}", poll.question);
    for option in poll.options {
        println!("Option: {} ({} votes)", option.label, option.votes);
    }
    println!("Total votes: {}", poll.total_votes);
}
[inline-code-end]
