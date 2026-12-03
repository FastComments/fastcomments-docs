## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| id | String | 是 |  |

## 回應

回傳:[`GetModeratorResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_moderator_response.rs)

## 範例

[inline-code-attrs-start title = 'get_moderator 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetModeratorParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "moderator-123456".to_string(),
};

let moderator_response = get_moderator(&configuration, params).await?;

if let Some(status) = moderator_response.status {
    if status == "success" {
        println!(
            "Fetched moderator: {:?}",
            moderator_response.moderator
        );
    }
}
[inline-code-end]