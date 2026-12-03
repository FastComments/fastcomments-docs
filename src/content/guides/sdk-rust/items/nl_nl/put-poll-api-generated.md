Voeg een poll toe aan een comment, of stel de volledige status in van de poll die deze al heeft.

Opties worden gematcht op id: een optie die wordt verzonden met de id van een bestaande optie behoudt zijn stemmen (en krijgt het
nieuwe label en de nieuwe positie), een optie die zonder id wordt verzonden wordt toegevoegd, en bestaande opties die niet in de lijst
staan worden verwijderd, samen met de op hen uitgebrachte stemmen.

Als je op een poll met stemmen geen bestaande optie-ids behoudt, worden ze allemaal verwijderd, dus dat vereist replaceVotes=true.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| comment_poll_put_input | models::CommentPollPutInput | Yes |  |
| replace_votes | bool | No |  |

## Response

Geeft terug: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Example

[inline-code-attrs-start title = 'put_poll Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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