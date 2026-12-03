req
tenantId
urlId
userIdWS

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| user_id_ws | String | Da |  |
| start_time | i64 | Da |  |
| end_time | i64 | Ne |  |

## Odgovor

Vraća: [`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## Primjer

[inline-code-attrs-start title = 'get_global_event_log Primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_global_event_log(
    configuration: &configuration::Configuration,
) -> Result<GetEventLogResponse, Error> {
    let params = GetGlobalEventLogParams {
        tenant_id: String::from("acme-corp-tenant"),
        url_id: String::from("news/quarterly-earnings-report"),
        user_id_ws: String::from("user-ws-8f3a2b"),
        start_time: 1717200000000_i64,
        end_time: Some(1717286400000_i64),
    };

    let response = get_global_event_log(configuration, params).await?;

    Ok(response)
}
[inline-code-end]