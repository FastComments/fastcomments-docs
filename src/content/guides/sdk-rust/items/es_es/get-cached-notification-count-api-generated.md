## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| id | String | Sí |  |

## Respuesta

Devuelve: [`GetCachedNotificationCountResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_cached_notification_count_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_cached_notification_count'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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