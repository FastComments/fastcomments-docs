將投票附加到評論，或設定其已有投票的完整狀態。

選項依 id 進行比對：帶有現有選項 id 的選項會保留其票數（並採用新的標籤與位置），未帶 id 的選項會被新增，而未出現在清單中的現有選項則會連同其票數一併移除。

在已有票數的投票上不保留任何現有選項 id 會刪除所有票數，因此需要 replaceVotes=true。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| comment_id | String | 是 |  |
| comment_poll_put_input | models::CommentPollPutInput | 是 |  |
| replace_votes | bool | 否 |  |

## 回應

回傳：[`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## 範例

[inline-code-attrs-start title = 'put_poll 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Dark mode".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Mobile app".to_string()),
                order: Some(2),
            },
        ]),
        ..Default::default()
    },
    replace_votes: Some(true),
};

let response: SavePollResponse = put_poll(&configuration, params).await?;
println!("Saved poll with status: {:?}", response.status);
[inline-code-end]