Neueste Kommentare in genau der Form, wie sie bei Webhook-Zustellungen verwendet werden, zum Aufbau von Integrationen (z. B. Zapier-Beispieldaten). Jedes Ereignis liefert dasselbe Kommentarobjekt, daher muss `event` nur gültig sein.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| event | models::WebhookEventName | Nein |  |
| limit | f64 | Nein |  |

## Antwort

Gibt zurück: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_webhook_sample_payloads Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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