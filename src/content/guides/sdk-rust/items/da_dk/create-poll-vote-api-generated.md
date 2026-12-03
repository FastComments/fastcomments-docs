Afgiv en stemme i en afstemning, eller flyt en eksisterende stemme til en anden mulighed. En vælger har højst én stemme pr.
afstemning, så et nyt kald for samme vælger flytter deres stemme frem for at tilføje en ny.

Dette følger sitets afstemningsindstillinger: hvis afstemning kun er tilladt for loggede brugere, afvises en stemme med kun en
anonUserId, og anonyme stemmer er begrænset pr. IP pr. afstemning.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_poll_vote_body | models::CreatePollVoteBody | Ja |  |

## Svar

Returnerer: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Eksempel

[inline-code-attrs-start title = 'create_poll_vote Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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