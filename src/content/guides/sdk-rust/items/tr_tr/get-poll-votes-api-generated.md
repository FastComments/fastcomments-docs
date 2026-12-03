Bir anketin toplamlarının ardındaki tekil oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu yüzden oylar her zaman tek bir anket için okunur - comment_id zorunludur. Bu, her sorguyu koleksiyonun zaten sahip olduğu indeksler üzerinde tutar.

Anketin gizlilik ayarına uyar: anonim bir anketin oyları okunamaz (poll-anonymous), ne burada ne de id ile.

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| voter_id | String | No |  |
| option_id | String | No |  |
| skip | i32 | No |  |

## Yanıt

Döndürür: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_poll_votes Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]