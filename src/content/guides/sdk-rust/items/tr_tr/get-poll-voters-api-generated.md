Hangi seçeneğe kimin oy verdiğini gösterir. Anonim anketler hiçbir zaman yanıt vermez, yalnızca yöneticilere açık anketler yalnızca bir yönetici veya moderatör için yanıt verir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| comment_id | String | Evet |  |
| url_id | String | Hayır |  |
| page | i32 | Hayır |  |
| search | String | Hayır |  |
| sso | String | Hayır |  |

## Yanıt

Döndürür: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## Örnek

[inline-code-attrs-start title = 'get_poll_voters Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPollVotersParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-4f8a2b".to_string(),
    url_id: Some("news/article".to_string()),
    page: Some(1),
    search: Some("jane".to_string()),
    sso: None,
};

let voters: GetPollVoterNamesSuccessResponse = get_poll_voters(&configuration, params).await?;

for voter in voters.voters.iter() {
    println!("Voter: {}", voter.name);
}
[inline-code-end]