Vedhæft en afstemning til en kommentar, eller angiv den fulde tilstand for den afstemning, den allerede har.

Svarmuligheder matches ud fra id: en mulighed sendt med id'et for en eksisterende mulighed bevarer sine stemmer (og får den nye label og position), en mulighed sendt uden id tilføjes, og eksisterende muligheder, der udelades fra listen, fjernes sammen med de afgivne stemmer på dem.

Hvis ingen eksisterende muligheds-id'er beholdes på en afstemning med stemmer, slettes alle, så det kræver replaceVotes=true.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| comment_id | String | Ja |  |
| comment_poll_put_input | models::CommentPollPutInput | Ja |  |
| replace_votes | bool | Nej |  |

## Svar

Returnerer: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Eksempel

[inline-code-attrs-start title = 'put_poll Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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