Прикрепляет опрос к комментарию или задаёт полное состояние опроса, который уже есть у комментария.

Варианты сопоставляются по id: вариант, отправленный с id существующего варианта, сохраняет свои голоса (и получает новую метку и позицию), вариант без id добавляется, а существующие варианты, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если не сохранить ни один id существующего варианта в опросе, за который уже есть голоса, все они будут удалены, поэтому в этом случае требуется replaceVotes=true.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| comment_poll_put_input | models::CommentPollPutInput | Да |  |
| replace_votes | bool | Нет |  |

## Ответ

Возвращает: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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