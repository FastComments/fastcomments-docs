Dołącz ankietę do komentarza lub ustaw pełny stan ankiety, którą już posiada.

Opcje są dopasowywane po id: opcja wysłana z id istniejącej opcji zachowuje swoje głosy (i przyjmuje nową etykietę oraz pozycję), opcja wysłana bez id jest dodawana, a istniejące opcje pominięte na liście są usuwane wraz z oddanymi na nie głosami.

Brak zachowania żadnego istniejącego id opcji w ankiecie, która ma głosy, powoduje usunięcie wszystkich z nich, więc wymaga to replaceVotes=true.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| comment_id | String | Tak |  |
| comment_poll_put_input | models::CommentPollPutInput | Tak |  |
| replace_votes | bool | Nie |  |

## Odpowiedź

Zwraca: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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