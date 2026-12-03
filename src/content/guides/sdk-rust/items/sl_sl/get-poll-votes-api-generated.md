Posamezni glasovi za rezultate ene ankete, od najstarejšega naprej.

Anketa pripada komentarju, zato se glasovi vedno berejo za eno anketo hkrati - commentId je obvezen. To
ohrani vsako poizvedbo na indeksih, ki jih zbirka že ima.

Upošteva zasebnost ankete: glasov anonimne ankete ni mogoče brati (poll-anonymous), niti tukaj niti po id.

## Parametri

| Ime | Vrsta | Obvezen | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| comment_id | String | Da |  |
| voter_id | String | Ne |  |
| option_id | String | Ne |  |
| skip | i32 | Ne |  |

## Odgovor

Vrne: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer get_poll_votes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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