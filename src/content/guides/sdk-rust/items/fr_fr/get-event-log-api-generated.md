req
tenantId
urlId
userIdWS

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| url_id | String | Oui |  |
| user_id_ws | String | Oui |  |
| start_time | i64 | Oui |  |
| end_time | i64 | Non |  |

## Réponse

Renvoie : [`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_event_log'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_latest_events(configuration: &configuration::Configuration) -> Result<(), Error> {
    let params = GetEventLogParams {
        tenant_id: String::from("acme-corp-tenant"),
        url_id: String::from("news/article-2024-launch"),
        user_id_ws: String::from("ws-user-88231"),
        start_time: 1735689600,
        end_time: Some(1735776000),
    };

    let response: GetEventLogResponse = get_event_log(configuration, params).await?;

    for entry in response.events.iter() {
        println!("event: {} at {}", entry.event_type, entry.timestamp);
    }

    Ok(())
}
[inline-code-end]