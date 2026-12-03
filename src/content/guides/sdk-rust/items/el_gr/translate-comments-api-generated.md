Μεταφράζει τα δοσμένα σχόλια στην τοπική ρύθμιση του widget. Διαθέσιμο μόνο όταν ο αντίστοιχος κανόνας προσαρμογής του widget έχει το Comment Translation ορισμένο σε Automatic ή Manual.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| url_id | String | Ναι |  |
| comment_translations_request | models::CommentTranslationsRequest | Ναι |  |
| sso | String | Όχι |  |
| locale | String | Όχι |  |

## Απάντηση

Επιστρέφει: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα translate_comments'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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