Priložite anketu uz komentar ili postavite potpuno stanje ankete koju već ima.

Opcije se usklađuju prema id-u: opcija poslana s id-om postojeće opcije zadržava svoje glasove (i preuzima novu
oznaku i poziciju), opcija poslana bez id-a dodaje se, a postojeće opcije izostavljene iz popisa uklanjaju se zajedno s
glasovima danima na njima.

Ako na anketi koja ima glasove ne zadržite nijedan id postojeće opcije, svi se glasovi brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| comment_id | String | Da |  |
| comment_poll_put_input | models::CommentPollPutInput | Da |  |
| replace_votes | bool | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Primjer

[inline-code-attrs-start title = 'put_poll Primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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