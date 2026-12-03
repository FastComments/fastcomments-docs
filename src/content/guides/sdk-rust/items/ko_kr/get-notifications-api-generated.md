## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| user_id | String | 아니요 |  |
| url_id | String | 아니요 |  |
| from_comment_id | String | 아니요 |  |
| viewed | bool | 아니요 |  |
| skip | f64 | 아니요 |  |

## 응답

반환값: [`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_notifications_response.rs)

## 예제

[inline-code-attrs-start title = 'get_notifications 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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