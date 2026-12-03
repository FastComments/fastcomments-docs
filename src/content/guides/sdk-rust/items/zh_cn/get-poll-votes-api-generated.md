单个投票背后的各项投票记录，按时间从旧到新排列。

投票属于某条评论，因此投票记录总是按单个投票逐次读取 - 必须提供 commentId。这确保每个查询都能利用集合已有的索引。

遵循投票的隐私设置：匿名投票的投票记录无法读取（poll-anonymous），无论是通过此接口还是通过 id。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| comment_id | String | 是 |  |
| voter_id | String | 否 |  |
| option_id | String | 否 |  |
| skip | i32 | 否 |  |

## 响应

返回：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## 示例

[inline-code-attrs-start title = 'get_poll_votes 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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