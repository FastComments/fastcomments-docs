दिए गए कमेंट्स को विजेट लोकेल में अनुवादित करता है। केवल तब उपलब्ध जब संबंधित विजेट कस्टमाइज़ेशन रूल में Comment Translation को Automatic या Manual पर सेट किया गया हो।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| comment_translations_request | models::CommentTranslationsRequest | हाँ |  |
| sso | String | नहीं |  |
| locale | String | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/comment_translations_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'translate_comments उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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