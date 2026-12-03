Окремі голоси, що формують підсумки одного опитування, від найстаріших до найновіших.

Опитування належить до коментаря, тому голоси завжди зчитуються по одному опитуванню за раз - commentId є обов'язковим. Це
зберігає кожен запит на індексах, які колекція вже має.

Дотримується налаштувань приватності опитування: голоси анонімного опитування не можна зчитувати (poll-anonymous), ані тут, ані за id.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| comment_id | String | Так |  |
| voter_id | String | Ні |  |
| option_id | String | Ні |  |
| skip | i32 | Ні |  |

## Відповідь

Повертає: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад get_poll_votes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]