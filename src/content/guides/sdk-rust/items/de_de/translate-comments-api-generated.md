Übersetzt die angegebenen Kommentare in die Widget-Sprache. Nur verfügbar, wenn die entsprechende Widget-Anpassungsregel für Comment Translation auf Automatic oder Manual eingestellt ist.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| comment_translations_request | models::CommentTranslationsRequest | Ja |  |
| sso | String | Nein |  |
| locale | String | Nein |  |

## Antwort

Gibt zurück: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## Beispiel

[inline-code-attrs-start title = 'translate_comments Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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