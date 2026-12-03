Verilen yorumları widget yereline çevirir. Yalnızca eşleşen widget özelleştirme kuralında Comment Translation (Yorum Çevirisi) Automatic (Otomatik) veya Manual (Manuel) olarak ayarlandığında kullanılabilir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| url_id | String | Evet |  |
| comment_translations_request | models::CommentTranslationsRequest | Evet |  |
| sso | String | Hayır |  |
| locale | String | Hayır |  |

## Yanıt

Döndürür: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## Örnek

[inline-code-attrs-start title = 'translate_comments Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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