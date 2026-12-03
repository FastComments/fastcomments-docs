Проголосуйте в опросе или переместите существующий голос на другой вариант. У избирателя не более одного голоса на
опрос, поэтому повторный вызов для того же избирателя перемещает его голос, а не добавляет новый.

Действуют настройки опросов сайта: если голосование разрешено только авторизованным пользователям, голос с одним
anonUserId отклоняется, а анонимные голоса ограничиваются по частоте на IP на опрос.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| create_poll_vote_body | models::CreatePollVoteBody | Да |  |

## Ответ

Возвращает: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
println!("Голос записан: {:?}", response);
[inline-code-end]