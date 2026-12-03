## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |

## Response

Geeft terug: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_cached_notification_count_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_cached_notification_count Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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