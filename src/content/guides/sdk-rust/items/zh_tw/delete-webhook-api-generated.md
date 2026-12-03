取消訂閱（REST hook 取消訂閱）。只有透過此 API 建立的訂閱才能在此刪除；由儀表板管理的 webhooks 請在儀表板中編輯。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |

## 回應

回傳：[`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## 範例

[inline-code-attrs-start title = 'delete_webhook 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn remove_webhook() -> Result<ApiEmptyResponse, Error> {
    let params = DeleteWebhookParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("wh-8f14e2a9b3c7"),
    };

    let response = delete_webhook(&configuration, params).await?;

    Ok(response)
}
[inline-code-end]