## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| user_id | String | いいえ |  |
| url_id | String | いいえ |  |
| from_comment_id | String | いいえ |  |
| viewed | bool | いいえ |  |
| skip | f64 | いいえ |  |

## レスポンス

戻り値: [`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_notifications_response.rs)

## 例

[inline-code-attrs-start title = 'get_notifications の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetNotificationsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    user_id: Some("user_88273".to_string()),
    url_id: Some("news/article".to_string()),
    from_comment_id: Some("comment_52910".to_string()),
    viewed: Some(false),
    skip: Some(0.0),
};

let notifications = get_notifications(&configuration, params).await?;

for notification in notifications.notifications.iter() {
    println!("Notification {}: {:?}", notification.id, notification.notification_type);
}
[inline-code-end]