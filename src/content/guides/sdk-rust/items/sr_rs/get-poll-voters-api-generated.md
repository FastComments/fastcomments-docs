Ко је гласао за коју опцију. Анонимне анкете никада не дају одговор, а анкете само за администраторе дају одговор само за администратора или модератора.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| url_id | String | Не |  |
| page | i32 | Не |  |
| search | String | Не |  |
| sso | String | Не |  |

## Одговор

Враћа: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_voter_names_success_response.rs)

## Пример

[inline-code-attrs-start title = 'get_poll_voters Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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