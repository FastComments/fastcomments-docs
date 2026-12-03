## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| namespace | String | Evet |  |
| component | String | Evet |  |
| locale | String | Hayır |  |
| use_full_translation_ids | bool | Hayır |  |

## Yanıt

Döndürür: [`GetTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_translations_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_translations Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn example() -> Result<GetTranslationsResponse, Error> {
    let params = GetTranslationsParams {
        namespace: "fastcomments".to_string(),
        component: "comment-widget".to_string(),
        locale: Some("es-MX".to_string()),
        use_full_translation_ids: Some(true),
    };

    let response = get_translations(&configuration, params).await?;
    Ok(response)
}
[inline-code-end]