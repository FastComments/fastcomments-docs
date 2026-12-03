## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| create_question_result_body | models::CreateQuestionResultBody | Да |  |

## Отговор

Връща: [`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_question_result_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за create_question_result'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let create_question_result_body = models::CreateQuestionResultBody {
    question_id: Some("qst_102938475".to_string()),
    answer: Some("Ръководството за интеграция разреши проблема ми.".to_string()),
    sentiment: Some("positive".to_string()),
    ..Default::default()
};

let params = CreateQuestionResultParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_question_result_body,
};

let result = create_question_result(&configuration, params).await?;

println!("Question result created with status: {:?}", result.status);
[inline-code-end]