## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| namespace | String | Ja |  |
| component | String | Ja |  |
| locale | String | Nein |  |
| use_full_translation_ids | bool | Nein |  |

## Antwort

Gibt zurück: [`GetTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_translations_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_translations Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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