## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| user_id | String | Нет |  |
| url_id | String | Нет |  |
| from_comment_id | String | Нет |  |
| viewed | bool | Нет |  |
| skip | f64 | Нет |  |

## Ответ

Возвращает: [`GetNotificationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_notifications_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_notifications'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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