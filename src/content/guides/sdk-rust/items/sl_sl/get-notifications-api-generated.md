## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| user_id | String | Ne |  |
| url_id | String | Ne |  |
| from_comment_id | String | Ne |  |
| viewed | bool | Ne |  |
| skip | f64 | Ne |  |

## Odgovor

Vrne: [`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_notifications_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za get_notifications'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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