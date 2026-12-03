req
tenantId
urlId
userIdWS

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |
| user_id_ws | String | 예 |  |
| start_time | i64 | 예 |  |
| end_time | i64 | 아니요 |  |

## 응답

반환값: [`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## 예제

[inline-code-attrs-start title = 'get_event_log 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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