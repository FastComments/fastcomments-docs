Ostatnie komentarze w dokładnie takiej formie, jakiej używają dostarczenia webhooków, do budowania integracji (na przykład przykładowe dane Zapier). Każde zdarzenie dostarcza ten sam obiekt komentarza, więc `event` musi być jedynie poprawny.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| event | models::WebhookEventName | Nie |  |
| limit | f64 | Nie |  |

## Odpowiedź

Zwraca: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład get_webhook_sample_payloads'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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