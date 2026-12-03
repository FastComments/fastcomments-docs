## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| page | f64 | No |  |

## Risposta

Restituisce: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_hash_tags_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_hash_tags'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetHashTagsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    page: Some(1.0),
};

let response: GetHashTagsResponse = get_hash_tags(&configuration, params).await?;

if let Some(hashtags) = response.hashtags {
    for tag in hashtags {
        println!("tag: {}, count: {}", tag.tag, tag.count.unwrap_or(0.0));
    }
}
[inline-code-end]