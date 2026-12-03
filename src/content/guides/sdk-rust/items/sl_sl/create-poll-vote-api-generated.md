Oddajte glas na anketi ali premaknite obstoječi glas na drugo možnost. Glasovalec ima največ en glas na
anketo, zato ponovni klic za istega glasovalca premakne njegov glas, namesto da bi ga dodal.

To upošteva nastavitve anket spletnega mesta: če je glasovanje omogočeno samo prijavljenim uporabnikom, je
glas z le anonUserId zavrnjen, anonimni glasovi pa so omejeni glede na hitrost na IP na anketo.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| create_poll_vote_body | models::CreatePollVoteBody | Da |  |

## Odgovor

Vrne: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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