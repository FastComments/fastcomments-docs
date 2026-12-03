## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| comment_id | String | Evet |  |
| vote_poll_body | models::VotePollBody | Evet |  |
| url_id | String | Hayır |  |
| broadcast_id | String | Hayır |  |
| sso | String | Hayır |  |

## Yanıt

Döndürür: [`VotePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/vote_poll_response.rs)

## Örnek

[inline-code-attrs-start title = 'vote_poll Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
        println!("Seçenek {}: {} oy", option.label, option.vote_count);
    }
}
[inline-code-end]