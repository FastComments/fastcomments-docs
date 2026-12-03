Pojedinačni glasovi iza zbroja jedne ankete, od najstarijih prema najnovijima.

Anketa pripada komentaru, pa se glasovi uvijek dohvaćaju za jednu anketu istovremeno - commentId je obavezan. To
osigurava da svaki upit koristi indekse koje kolekcija već ima.

Poštuje privatnost ankete: glasovi anonimne ankete ne mogu se čitati (poll-anonymous), ni ovdje ni po id-u.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| comment_id | String | Da |  |
| voter_id | String | Ne |  |
| option_id | String | Ne |  |
| skip | i32 | Ne |  |

## Odgovor

Vraća: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Primjer

[inline-code-attrs-start title = 'get_poll_votes primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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