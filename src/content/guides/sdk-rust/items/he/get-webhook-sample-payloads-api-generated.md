תגובות אחרונות בדיוק בצורה שבה משתמשות משלוחי webhook, לצורך בניית אינטגרציות (למשל נתוני דוגמה של
Zapier). כל אירוע משלח את אותו אובייקט תגובה, ולכן `event` רק צריך להיות תקף.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| event | models::WebhookEventName | No |  |
| limit | f64 | No |  |

## תגובה

מחזיר: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-get_webhook_sample_payloads'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_webhook_sample_payloads(
    configuration: &configuration::Configuration,
) -> Result<GetWebhookSamplePayloadsResponse, Error> {
    let params = GetWebhookSamplePayloadsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        event: Some(models::WebhookEventName::CommentCreated),
        limit: Some(10.0),
    };

    let response = get_webhook_sample_payloads(configuration, params).await?;
    println!("Fetched {} sample payloads", response.status);

    Ok(response)
}
[inline-code-end]