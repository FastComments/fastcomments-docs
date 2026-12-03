在投票中記錄一票，或將現有票移至不同選項。每位投票者在每個投票中最多只有一票，因此對同一投票者再次呼叫此方法會移動其票，而不是新增一票。

此操作遵循網站的投票設定：若投票設定為僅限已登入使用者，僅帶有 anonUserId 的投票將被拒絕，且匿名投票會依 IP 並按投票進行速率限制。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| create_poll_vote_body | models::CreatePollVoteBody | 是 |  |

## 回應

回傳：[`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## 範例

[inline-code-attrs-start title = 'create_poll_vote 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreatePollVoteParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_poll_vote_body: models::CreatePollVoteBody {
        poll_id: "poll_8f2b7c9d".to_string(),
        option_id: "option_blue_theme".to_string(),
        comment_id: Some("comment_1a2b3c4d".to_string()),
        url: Some("news/article".to_string()),
        user_id: Some("user_9d8e7f".to_string()),
    },
};

let response = create_poll_vote(&configuration, params).await?;
println!("Vote recorded: {:?}", response);
[inline-code-end]