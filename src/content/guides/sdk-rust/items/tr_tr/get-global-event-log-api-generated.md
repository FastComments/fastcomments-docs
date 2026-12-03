req
tenantId
urlId
userIdWS

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| url_id | String | Evet |  |
| user_id_ws | String | Evet |  |
| start_time | i64 | Evet |  |
| end_time | i64 | Hayır |  |

## Yanıt

Döndürür: [`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_global_event_log Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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