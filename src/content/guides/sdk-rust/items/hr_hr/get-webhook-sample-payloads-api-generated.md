Nedavni komentari u točno onom obliku kakav koriste webhook dostave, za izgradnju integracija (na primjer Zapier
primjerci podataka). Svaki događaj dostavlja isti objekt komentara, tako da `event` samo mora biti valjan.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| event | models::WebhookEventName | Ne |  |
| limit | f64 | Ne |  |

## Odgovor

Vraća: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Primjer

[inline-code-attrs-start title = 'get_webhook_sample_payloads primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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