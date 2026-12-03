Commentaires récents exactement sous la forme utilisée par les livraisons de webhooks, pour créer des intégrations (par exemple des données d'exemple Zapier). Chaque événement livre le même objet de commentaire, donc seul `event` doit être valide.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| event | models::WebhookEventName | Non |  |
| limit | f64 | Non |  |

## Réponse

Retourne : [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple get_webhook_sample_payloads'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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