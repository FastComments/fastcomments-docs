## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| comment_id | String | Ναι |  |
| vote_poll_body | models::VotePollBody | Ναι |  |
| url_id | String | Όχι |  |
| broadcast_id | String | Όχι |  |
| sso | String | Όχι |  |

## Απάντηση

Επιστρέφει: [`VotePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/vote_poll_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα vote_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = VotePollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_abc123".to_string(),
    vote_poll_body: models::VotePollBody {
        option_id: "poll_option_2".to_string(),
    },
    url_id: Some("/news/article".to_string()),
    broadcast_id: Some("broadcast_12345".to_string()),
    sso: Some("sso-token-xyz".to_string()),
};

let response: VotePollResponse = vote_poll(&configuration, params).await?;

if let Some(poll) = response.comment_poll {
    for option in poll.options {
        println!("Option {}: {} votes", option.label, option.vote_count);
    }
}
[inline-code-end]