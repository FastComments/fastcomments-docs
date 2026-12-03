Prevede dane komentarje v jezik widgeta. Na voljo le, kadar ima ustrezen pravilnik prilagoditve widgeta nastavitev Comment Translation na vrednost Automatic ali Manual.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| comment_translations_request | models::CommentTranslationsRequest | Da |  |
| sso | String | Ne |  |
| locale | String | Ne |  |

## Odgovor

Vrne: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za translate_comments'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = TranslateCommentsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/rust-1-85-release".to_string(),
    comment_translations_request: models::CommentTranslationsRequest {
        target_language: "es".to_string(),
        comment_ids: Some(vec!["comment-7f3a2b".to_string(), "comment-9d4e1c".to_string()]),
    },
    sso: Some("sso-token-abc123".to_string()),
    locale: Some("en-US".to_string()),
};

let translations: CommentTranslationsResponse =
    translate_comments(&configuration, params).await?;
println!("Translated comments: {:?}", translations);
[inline-code-end]