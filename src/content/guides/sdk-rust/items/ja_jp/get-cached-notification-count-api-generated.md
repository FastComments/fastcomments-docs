## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| id | String | はい |  |

## レスポンス

戻り値: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_cached_notification_count_response.rs)

## 例

[inline-code-attrs-start title = 'get_cached_notification_count の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetCachedNotificationCountParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("user-8f4c2a91"),
};

match get_cached_notification_count(&configuration, params).await {
    Ok(response) => {
        if let Some(count) = response.count {
            println!("Notification count: {}", count);
        }
    }
    Err(err) => {
        eprintln!("Failed to fetch notification count: {:?}", err);
    }
}
[inline-code-end]