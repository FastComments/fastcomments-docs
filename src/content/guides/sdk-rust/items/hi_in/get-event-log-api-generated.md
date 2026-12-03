req
tenantId
urlId
userIdWS

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| user_id_ws | String | हाँ |  |
| start_time | i64 | हाँ |  |
| end_time | i64 | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetEventLogResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_event_log_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_event_log उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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