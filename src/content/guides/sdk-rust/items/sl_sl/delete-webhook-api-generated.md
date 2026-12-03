Odjave (REST hook unsubscribe). Tukaj je mogoče izbrisati samo naročnine, ustvarjene prek tega API-ja; webhooki, upravljani prek nadzorne plošče, se urejajo v nadzorni plošči.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| id | String | Da |  |

## Odgovor

Vrne: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer delete_webhook'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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