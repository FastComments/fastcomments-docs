Registra un voto su un sondaggio, oppure sposta un voto esistente verso un'opzione diversa. Un votante ha al massimo un voto per
sondaggio, quindi chiamare questa funzione di nuovo per lo stesso votante sposta il suo voto invece di aggiungerne uno.

Rispetta le impostazioni dei sondaggi del sito: se il voto è riservato solo agli utenti registrati, un voto con solo un
anonUserId viene rifiutato, e i voti anonimi sono limitati per IP per sondaggio.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| create_poll_vote_body | models::CreatePollVoteBody | Sì |  |

## Risposta

Restituisce: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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