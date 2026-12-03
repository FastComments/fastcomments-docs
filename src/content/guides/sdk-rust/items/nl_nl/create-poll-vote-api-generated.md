Stem op een poll, of verplaats een bestaande stem naar een andere optie. Een stemmer heeft maximaal één stem per
poll, dus het opnieuw aanroepen voor dezelfde stemmer verplaatst hun stem in plaats van er een toe te voegen.

Dit volgt de poll-instellingen van de site: als stemmen is ingesteld op alleen ingelogde gebruikers, wordt een stem met alleen een
anonUserId geweigerd, en anonieme stemmen worden per IP per poll beperkt in snelheid.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_poll_vote_body | models::CreatePollVoteBody | Ja |  |

## Response

Retourneert: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'create_poll_vote Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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