コメントに投票(アンケート)を添付したり、既に添付されている投票の完全な状態を設定します。

オプションは id によって照合されます: 既存のオプションと同じ id を持つオプションを送信すると、その投票数は保持され(新しいラベルと位置が適用され)、id なしで送信されたオプションは追加され、リストに含まれていない既存のオプションは、それに対して投じられた投票とともに削除されます。

投票がある投票で既存のオプション id を一切残さない場合、すべての投票が削除されるため、その場合は replaceVotes=true が必要です。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| comment_id | String | はい |  |
| comment_poll_put_input | models::CommentPollPutInput | はい |  |
| replace_votes | bool | いいえ |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## 例

[inline-code-attrs-start title = 'put_poll の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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