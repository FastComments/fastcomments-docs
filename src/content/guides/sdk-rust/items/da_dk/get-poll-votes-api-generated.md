De enkelte stemmer bag en afstemnings resultater, ældste først.

En afstemning hører til en kommentar, så stemmer læses altid én afstemning ad gangen - commentId er påkrævet. Det
sikrer, at alle forespørgsler bruger de indekser, som samlingen allerede har.

Overholder afstemningens privatliv: stemmerne på en anonym afstemning kan ikke læses (poll-anonymous), hverken her eller via id.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| comment_id | String | Ja |  |
| voter_id | String | Nej |  |
| option_id | String | Nej |  |
| skip | i32 | Nej |  |

## Svar

Returnerer: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Eksempel

[inline-code-attrs-start title = 'get_poll_votes Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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