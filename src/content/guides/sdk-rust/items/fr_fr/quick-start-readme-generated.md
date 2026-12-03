### Utilisation de l'API publique

```rust,no_run
use fastcomments_sdk::client::apis::configuration::Configuration;
use fastcomments_sdk::client::apis::public_api;

#[tokio::main]
async fn main() {
    // Créer la configuration de l'API
    let config = Configuration::new();

    // Récupérer les commentaires d'une page
    let result = public_api::get_comments_public(
        &config,
        public_api::GetCommentsPublicParams {
            tenant_id: "your-tenant-id".to_string(),
            url_id: "page-url-id".to_string(),
            page: None,
            direction: None,
            sso: None, // passer un jeton SSO pour récupérer en tant que cet utilisateur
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

### Utilisation de l'API authentifiée

```rust,no_run
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};
use fastcomments_sdk::client::apis::default_api;

#[tokio::main]
async fn main() {
    // Créer la configuration avec une clé API
    let mut config = Configuration::new();
    config.api_key = Some(ApiKey {
        prefix: None,
        key: "your-api-key".to_string(),
    });

    // Récupérer les commentaires via l'API authentifiée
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

### Utilisation de l'API de modération

Les méthodes de modération alimentent le tableau de bord du modérateur. Elles agissent en tant que modérateur plutôt qu'avec une clé API, donc passez le jeton SSO de ce modérateur (voir [Utilisation de SSO pour l'authentification](#quick-start-readme-generated)).

```rust,no_run
use fastcomments_sdk::client::apis::configuration::Configuration;
use fastcomments_sdk::client::apis::moderation_api;

#[tokio::main]
async fn main() {
    let config = Configuration::new();
    let sso_token = "the-moderators-sso-token".to_string();

    // Compter les commentaires en attente dans la file de modération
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

### Utilisation de SSO pour l'authentification

```rust
use fastcomments_sdk::sso::{
    fastcomments_sso::FastCommentsSSO,
    secure_sso_user_data::SecureSSOUserData,
};

fn main() {
    let api_key = "your-api-key".to_string();

    // Créer des données utilisateur SSO sécurisées (côté serveur uniquement !)
    let user_data = SecureSSOUserData::new(
        "user-123".to_string(),           // ID utilisateur
        "user@example.com".to_string(),   // E-mail
        "John Doe".to_string(),            // Nom d'utilisateur
        "https://example.com/avatar.jpg".to_string(), // URL de l'avatar
    );

    // Générer un jeton SSO
    let sso = FastCommentsSSO::new_secure(api_key, &user_data).unwrap();
    let token = sso.create_token().unwrap();

    println!("SSO Token: {}", token);
    // Passez ce jeton à votre frontend pour l'authentification
}
```