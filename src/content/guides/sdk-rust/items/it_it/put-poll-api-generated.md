Allega un sondaggio a un commento, oppure imposta lo stato completo del sondaggio che possiede già.

Le opzioni vengono abbinate tramite id: un'opzione inviata con l'id di un'opzione esistente mantiene i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dall'elenco
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere alcun id di opzione esistente su un sondaggio che ha voti li elimina tutti, quindi è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| comment_id | String | Sì |  |
| comment_poll_put_input | models::CommentPollPutInput | Sì |  |
| replace_votes | bool | No |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Dark mode".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Mobile app".to_string()),
                order: Some(2),
            },
        ]),
        ..Default::default()
    },
    replace_votes: Some(true),
};

let response: SavePollResponse = put_poll(&configuration, params).await?;
println!("Saved poll with status: {:?}", response.status);
[inline-code-end]