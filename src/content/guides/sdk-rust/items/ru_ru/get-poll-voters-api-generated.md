Кто проголосовал за какой вариант. Анонимные опросы никогда не возвращают ответ, опросы только для администраторов возвращают ответ только для администратора или модератора.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| url_id | String | Нет |  |
| page | i32 | Нет |  |
| search | String | Нет |  |
| sso | String | Нет |  |

## Ответ

Возвращает: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_poll_voters'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPollVotersParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-4f8a2b".to_string(),
    url_id: Some("news/article".to_string()),
    page: Some(1),
    search: Some("jane".to_string()),
    sso: None,
};

let voters: GetPollVoterNamesSuccessResponse = get_poll_voters(&configuration, params).await?;

for voter in voters.voters.iter() {
    println!("Voter: {}", voter.name);
}
[inline-code-end]