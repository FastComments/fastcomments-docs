Проголосуйте в опитуванні або перемістіть наявний голос на інший варіант. У виборця може бути не більше одного голосу на
опитування, тому повторний виклик для того самого виборця переміщує його голос, а не додає новий.

Це дотримується налаштувань опитувань сайту: якщо голосування дозволене лише для авторизованих користувачів, голос лише з
anonUserId буде відхилено, а анонімні голоси обмежуються за частотою за IP на кожне опитування.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| create_poll_vote_body | models::CreatePollVoteBody | Так |  |

## Відповідь

Повертає: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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