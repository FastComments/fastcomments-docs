單一投票統計背後的個別投票紀錄，由舊到新排列。

投票屬於某則留言，因此投票紀錄一次只能讀取一個投票 - commentId 為必填。這確保每個查詢都能使用集合既有的索引。

遵守投票的隱私設定：匿名投票的投票紀錄無法被讀取（poll-anonymous），無論是透過此端點或依 id 查詢。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| comment_id | String | 是 |  |
| voter_id | String | 否 |  |
| option_id | String | 否 |  |
| skip | i32 | 否 |  |

## 回應

回傳：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## 範例

[inline-code-attrs-start title = 'get_poll_votes 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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