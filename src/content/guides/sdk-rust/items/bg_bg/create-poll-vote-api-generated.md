Записва глас при гласуване в анкета или премества съществуващ глас към друга опция. Всеки гласоподавател има най-много един глас на
анкета, така че повторно извикване за същия гласоподавател премества неговия глас, вместо да добавя нов.

Това спазва настройките на сайта за анкети: ако гласуването е разрешено само за влезли потребители, глас с само
anonUserId се отхвърля, а анонимните гласове са ограничени по скорост на IP на анкета.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| create_poll_vote_body | models::CreatePollVoteBody | Да |  |

## Отговор

Връща: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
println!("Гласът е записан: {:?}", response);
[inline-code-end]