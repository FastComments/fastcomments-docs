Désabonnements (REST hook unsubscribe). Seuls les abonnements créés via cette API peuvent être
supprimés ici ; les webhooks gérés depuis le tableau de bord sont modifiés dans le tableau de bord.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| id | String | Oui |  |

## Réponse

Retourne : [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple de delete_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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