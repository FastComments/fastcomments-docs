Attachez un sondage à un commentaire, ou définissez l'état complet du sondage qu'il possède déjà.

Les options sont appariées par id : une option envoyée avec l'id d'une option existante conserve ses votes (et prend le
nouveau libellé et la nouvelle position), une option envoyée sans id est ajoutée, et les options existantes absentes de la liste
sont supprimées avec les votes exprimés sur celles-ci.

Ne conserver aucun id d'option existante sur un sondage ayant des votes supprime tous ces votes, ce qui nécessite donc replaceVotes=true.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| comment_id | String | Oui |  |
| comment_poll_put_input | models::CommentPollPutInput | Oui |  |
| replace_votes | bool | Non |  |

## Réponse

Retourne : [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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