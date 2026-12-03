## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| id | String | Да |  |

## Ответ

Возвращает: [`GetQuestionConfigResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_config_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_question_config'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetQuestionConfigParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("q-8f3b2c1a"),
};

let question_config = get_question_config(&configuration, params).await?;

println!("Question: {}", question_config.question.unwrap_or_default());
println!("Status: {:?}", question_config.status);
[inline-code-end]