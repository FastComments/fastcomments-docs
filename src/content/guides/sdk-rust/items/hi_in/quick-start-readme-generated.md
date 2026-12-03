### पब्लिक API का उपयोग करना

```rust,no_run
use fastcomments_sdk::client::apis::configuration::Configuration;
use fastcomments_sdk::client::apis::public_api;

#[tokio::main]
async fn main() {
    // API कॉन्फ़िगरेशन बनाएँ
    let config = Configuration::new();

    // किसी पेज के लिए कमेंट्स प्राप्त करें
    let result = public_api::get_comments_public(
        &config,
        public_api::GetCommentsPublicParams {
            tenant_id: "your-tenant-id".to_string(),
            url_id: "page-url-id".to_string(),
            page: None,
            direction: None,
            sso: None, // उस यूज़र के रूप में प्राप्त करने के लिए SSO टोकन पास करें
            skip: None,
            skip_children: None,
            limit: None,
            limit_children: None,
            count_children: None,
            fetch_page_for_comment_id: None,
            include_config: None,
            count_all: None,
            includei10n: None,
            locale: None,
            modules: None,
            is_crawler: None,
            include_notification_count: None,
            as_tree: None,
            max_tree_depth: None,
            use_full_translation_ids: None,
            parent_id: None,
            search_text: None,
            hash_tags: None,
            user_id: None,
            custom_config_str: None,
            after_comment_id: None,
            before_comment_id: None,
            question_id: None,
            question_value: None,
        },
    )
    .await;

    match result {
        Ok(response) => {
            println!("Found {} comments", response.comments.len());
            for comment in response.comments {
                println!("Comment: {:?}", comment);
            }
        }
        Err(e) => eprintln!("Error fetching comments: {:?}", e),
    }
}
```

### ऑथेंटिकेटेड API का उपयोग करना

```rust,no_run
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};
use fastcomments_sdk::client::apis::default_api;

#[tokio::main]
async fn main() {
    // API की के साथ कॉन्फ़िगरेशन बनाएँ
    let mut config = Configuration::new();
    config.api_key = Some(ApiKey {
        prefix: None,
        key: "your-api-key".to_string(),
    });

    // ऑथेंटिकेटेड API का उपयोग करके कमेंट्स प्राप्त करें
    let result = default_api::get_comments(
        &config,
        default_api::GetCommentsParams {
            tenant_id: "your-tenant-id".to_string(),
            url_id: Some("page-url-id".to_string()),
            page: None,
            limit: None,
            skip: None,
            as_tree: None,
            skip_children: None,
            limit_children: None,
            max_tree_depth: None,
            user_id: None,
            anon_user_id: None,
            context_user_id: None,
            hash_tag: None,
            parent_id: None,
            direction: None,
            from_date: None,
            to_date: None,
        },
    )
    .await;

    match result {
        Ok(response) => {
            println!("Found {} comments", response.comments.len());
            for comment in response.comments {
                println!("Comment ID: {}, Text: {}", comment.id, comment.comment);
            }
        }
        Err(e) => eprintln!("Error: {:?}", e),
    }
}
```

### मॉडरेशन API का उपयोग करना

मॉडरेशन मेथड्स मॉडरेटर डैशबोर्ड को सपोर्ट करते हैं। ये API की के बजाय एक मॉडरेटर के रूप में काम करते हैं, इसलिए उस मॉडरेटर का SSO टोकन पास करें ([ऑथेंटिकेशन के लिए SSO का उपयोग करना](#quick-start-readme-generated) देखें)।

```rust,no_run
use fastcomments_sdk::client::apis::configuration::Configuration;
use fastcomments_sdk::client::apis::moderation_api;

#[tokio::main]
async fn main() {
    let config = Configuration::new();
    let sso_token = "the-moderators-sso-token".to_string();

    // मॉडरेशन क्यू में प्रतीक्षारत कमेंट्स की गिनती करें
    let result = moderation_api::get_count(
        &config,
        moderation_api::GetCountParams {
            tenant_id: "your-tenant-id".to_string(),
            text_search: None,
            by_ip_from_comment: None,
            filter: None,
            search_filters: None,
            demo: None,
            sso: Some(sso_token),
        },
    )
    .await;

    match result {
        Ok(response) => println!("Comments to moderate: {}", response.count),
        Err(e) => eprintln!("Error: {:?}", e),
    }
}
```

### ऑथेंटिकेशन के लिए SSO का उपयोग करना

```rust
use fastcomments_sdk::sso::{
    fastcomments_sso::FastCommentsSSO,
    secure_sso_user_data::SecureSSOUserData,
};

fn main() {
    let api_key = "your-api-key".to_string();

    // सुरक्षित SSO यूज़र डेटा बनाएँ (केवल सर्वर-साइड!)
    let user_data = SecureSSOUserData::new(
        "user-123".to_string(),           // यूज़र ID
        "user@example.com".to_string(),   // ईमेल
        "John Doe".to_string(),            // यूज़रनेम
        "https://example.com/avatar.jpg".to_string(), // अवतार URL
    );

    // SSO टोकन जेनरेट करें
    let sso = FastCommentsSSO::new_secure(api_key, &user_data).unwrap();
    let token = sso.create_token().unwrap();

    println!("SSO Token: {}", token);
    // ऑथेंटिकेशन के लिए यह टोकन अपने फ्रंटएंड को पास करें
}
```