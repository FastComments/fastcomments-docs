撤回投票。所投选项的票数将相应减少。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |

## 响应

返回：[`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/delete_poll_vote_response.rs)

## 示例

[inline-code-attrs-start title = 'delete_poll_vote 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeletePollVoteParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("poll-vote-84a1f9c2"),
};

let response: DeletePollVoteResponse = delete_poll_vote(&configuration, params).await?;

if response.status == ApiStatus::Success {
    println!("Poll vote deleted: {:?}", response.poll);
} else {
    eprintln!("Failed to delete poll vote");
}
[inline-code-end]