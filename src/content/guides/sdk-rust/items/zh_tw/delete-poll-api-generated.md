從留言中移除投票，並刪除其上所有已投的票。留言本身則保持不變。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| comment_id | String | 是 |  |

## 回應

回傳：[`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## 範例

[inline-code-attrs-start title = 'delete_poll 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = DeletePollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_a83f2b9c-4d1e-4f6a-8b2c-9e7d1f5a3c8b"),
};

let result = delete_poll(&configuration, params).await?;
[inline-code-end]