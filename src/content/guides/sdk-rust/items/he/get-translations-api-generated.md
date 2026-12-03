## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| namespace | String | כן |  |
| component | String | כן |  |
| locale | String | לא |  |
| use_full_translation_ids | bool | לא |  |

## תשובה

מחזיר: [`GetTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_translations_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_translations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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