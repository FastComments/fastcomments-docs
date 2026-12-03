指定されたコメントをウィジェットのロケールに翻訳します。対応するウィジェットカスタマイズルールで「Comment Translation」が「Automatic」または「Manual」に設定されている場合にのみ利用可能です。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| url_id | String | はい |  |
| comment_translations_request | models::CommentTranslationsRequest | はい |  |
| sso | String | いいえ |  |
| locale | String | いいえ |  |

## レスポンス

戻り値: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## 例

[inline-code-attrs-start title = 'translate_comments の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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