Abmeldungen (REST-Hook-Abmeldung). Nur über diese API erstellte Abonnements können hier gelöscht werden; im Dashboard verwaltete Webhooks werden im Dashboard bearbeitet.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |

## Antwort

Gibt zurück: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Beispiel

[inline-code-attrs-start title = 'delete_webhook Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn remove_webhook() -> Result<ApiEmptyResponse, Error> {
    let params = DeleteWebhookParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("wh-8f14e2a9b3c7"),
    };

    let response = delete_webhook(&configuration, params).await?;

    Ok(response)
}
[inline-code-end]