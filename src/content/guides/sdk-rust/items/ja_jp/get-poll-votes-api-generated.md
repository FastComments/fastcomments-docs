1つの投票の集計の背後にある個々の投票を、古いものから順に返します。

投票はコメントに属するため、投票は常に1つの投票(ポール)ずつ読み取られます - commentId は必須です。これにより、すべてのクエリがコレクションが既に持つインデックスを使用するようになります。

投票のプライバシー設定に従います: 匿名投票の投票内容は読み取ることができません(poll-anonymous)。ここでも、id による取得でも同様です。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| comment_id | String | はい |  |
| voter_id | String | いいえ |  |
| option_id | String | いいえ |  |
| skip | i32 | いいえ |  |

## レスポンス

戻り値: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## 例

[inline-code-attrs-start title = 'get_poll_votes の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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