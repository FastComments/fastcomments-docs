Превежда дадените коментари на локала на уиджета. Налично само когато съответното правило за персонализиране на уиджета има Comment Translation зададено на Automatic или Manual.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| url_id | String | Да |  |
| comment_translations_request | models::CommentTranslationsRequest | Да |  |
| sso | String | Не |  |
| locale | String | Не |  |

## Отговор

Връща: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## Пример

[inline-code-attrs-start title = 'translate_comments Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
println!("Преведени коментари: {:?}", translations);
[inline-code-end]