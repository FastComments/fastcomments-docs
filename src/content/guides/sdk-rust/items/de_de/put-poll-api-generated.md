Füge eine Umfrage zu einem Kommentar hinzu oder setze den vollständigen Zustand der Umfrage, die er bereits hat.

Optionen werden anhand der id abgeglichen: Eine Option, die mit der id einer bestehenden Option gesendet wird, behält ihre Stimmen (und übernimmt das neue Label und die neue Position), eine Option ohne id wird hinzugefügt, und bestehende Optionen, die in der Liste fehlen, werden zusammen mit den auf sie abgegebenen Stimmen entfernt.

Wenn keine bestehenden Options-IDs auf einer Umfrage mit Stimmen beibehalten werden, werden alle gelöscht, daher ist dafür replaceVotes=true erforderlich.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| comment_id | String | Ja |  |
| comment_poll_put_input | models::CommentPollPutInput | Ja |  |
| replace_votes | bool | Nein |  |

## Antwort

Gibt zurück: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Beispiel

[inline-code-attrs-start title = 'put_poll Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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