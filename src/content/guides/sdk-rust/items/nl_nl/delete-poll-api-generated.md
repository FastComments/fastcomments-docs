Verwijder een poll van de bijbehorende reactie, samen met alle uitgebrachte stemmen. De reactie zelf blijft onaangetast.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| comment_id | String | Ja |  |

## Response

Geeft terug: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'delete_poll Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = DeletePollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_a83f2b9c-4d1e-4f6a-8b2c-9e7d1f5a3c8b"),
};

let result = delete_poll(&configuration, params).await?;
[inline-code-end]