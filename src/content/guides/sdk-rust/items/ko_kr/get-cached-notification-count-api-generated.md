## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_cached_notification_count_response.rs)

## 예제

[inline-code-attrs-start title = 'get_cached_notification_count 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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