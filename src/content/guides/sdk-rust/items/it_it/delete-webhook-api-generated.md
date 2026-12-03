Annullamento iscrizioni (REST hook unsubscribe). Solo le sottoscrizioni create tramite questa API possono essere
eliminate qui; i webhook gestiti dal dashboard vengono modificati nel dashboard.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| id | String | Sì |  |

## Risposta

Restituisce: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di delete_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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