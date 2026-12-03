주어진 댓글들을 위젯 로케일로 번역합니다. 일치하는 위젯 커스터마이즈 규칙의 Comment Translation이 Automatic 또는 Manual로 설정된 경우에만 사용할 수 있습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |
| comment_translations_request | models::CommentTranslationsRequest | 예 |  |
| sso | String | 아니요 |  |
| locale | String | 아니요 |  |

## 응답

반환값: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## 예제

[inline-code-attrs-start title = 'translate_comments 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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