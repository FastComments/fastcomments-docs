Додати опитування до коментаря або встановити повний стан опитування, яке вже існує.

Варіанти зіставляються за id: варіант, надісланий з id наявного варіанта, зберігає свої голоси (і отримує нову мітку та позицію), варіант без id додається, а наявні варіанти, відсутні у списку, видаляються разом із поданими за них голосами.

Якщо не зберегти жодного наявного id варіанта в опитуванні, що має голоси, усі вони будуть видалені, тому для цього потрібен replaceVotes=true.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| comment_id | String | Так |  |
| comment_poll_put_input | models::CommentPollPutInput | Так |  |
| replace_votes | bool | Ні |  |

## Відповідь

Повертає: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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