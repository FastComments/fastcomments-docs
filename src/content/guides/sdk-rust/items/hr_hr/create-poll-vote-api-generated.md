Zapišite glas u anketi ili premjestite postojeći glas na drugu opciju. Glasatelj ima najviše jedan glas po
anketi, pa ponovni poziv za istog glasatelja premješta njegov glas umjesto da dodaje novi.

Ovo poštuje postavke anketa stranice: ako je glasovanje ograničeno samo na prijavljene korisnike, glas s
samo anonUserId se odbacuje, a anonimni glasovi su ograničeni brzinom po IP adresi po anketi.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| create_poll_vote_body | models::CreatePollVoteBody | Da |  |

## Odgovor

Vraća: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Primjer

[inline-code-attrs-start title = 'create_poll_vote primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreatePollVoteParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_poll_vote_body: models::CreatePollVoteBody {
        poll_id: "poll_8f2b7c9d".to_string(),
        option_id: "option_blue_theme".to_string(),
        comment_id: Some("comment_1a2b3c4d".to_string()),
        url: Some("news/article".to_string()),
        user_id: Some("user_9d8e7f".to_string()),
    },
};

let response = create_poll_vote(&configuration, params).await?;
println!("Vote recorded: {:?}", response);
[inline-code-end]