Nedavni komentarji v točno isti obliki, kot jo uporabljajo dostave webhookov, namenjeni izdelavi integracij (na primer vzorčni podatki za
Zapier). Vsak dogodek dostavi isti objekt komentarja, zato mora biti le `event` veljaven.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| event | models::WebhookEventName | Ne |  |
| limit | f64 | Ne |  |

## Odgovor

Vrne: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za get_webhook_sample_payloads'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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