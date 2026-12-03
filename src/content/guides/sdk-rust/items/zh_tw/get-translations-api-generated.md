## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| namespace | String | 是 |  |
| component | String | 是 |  |
| locale | String | 否 |  |
| use_full_translation_ids | bool | 否 |  |

## 回應

回傳:[`GetTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_translations_response.rs)

## 範例

[inline-code-attrs-start title = 'get_translations 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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