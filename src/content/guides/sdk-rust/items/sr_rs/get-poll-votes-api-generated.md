Појединачни гласови који стоје иза укупних резултата једне анкете, од најстаријих ка најновијима.

Анкета припада коментару, тако да се гласови увек читају за једну анкету истовремено - commentId је обавезан. Тиме сваки упит остаје на индексима које колекција већ има.

Поштује приватност анкете: гласови анонимне анкете се не могу читати (poll-anonymous), ни овде ни по id-у.

## Параметри

| Назив | Тип | Обавезан | Опис |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| voter_id | String | Не |  |
| option_id | String | Не |  |
| skip | i32 | Не |  |

## Одговор

Враћа: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## Пример

[inline-code-attrs-start title = 'get_poll_votes пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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