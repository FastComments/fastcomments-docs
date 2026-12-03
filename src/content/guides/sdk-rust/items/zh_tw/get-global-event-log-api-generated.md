req
tenantId
urlId
userIdWS

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| user_id_ws | String | 是 |  |
| start_time | i64 | 是 |  |
| end_time | i64 | 否 |  |

## 回應

回傳:[`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## 範例

[inline-code-attrs-start title = 'get_global_event_log 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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