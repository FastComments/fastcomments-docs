## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| id | String | Ja |  |
| update_question_config_body | models::UpdateQuestionConfigBody | Ja |  |

## Response

Geeft terug: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'update_question_config Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let custom_option = models::CreateQuestionConfigBodyCustomOptionsInner {
    label: Some("How satisfied are you?".to_string()),
    value: Some("satisfied".to_string()),
    ..Default::default()
};

let condition = models::QuestionCondition {
    operator: Some(models::QuestionConditionOperator::EqualTo),
    question_id: Some("q-123".to_string()),
    value: Some("yes".to_string()),
    ..Default::default()
};

let body = models::UpdateQuestionConfigBody {
    label: Some("Would you recommend this product?".to_string()),
    input_type: Some("radio".to_string()),
    custom_options: Some(vec![custom_option]),
    sub_questions: Some(vec![models::SubQuestionCondition {
        condition: Some(condition),
        ..Default::default()
    }]),
    ..Default::default()
};

let params = UpdateQuestionConfigParams {
    tenant_id: "acme-corp-tenant".to_string(),
    id: "question-config-001".to_string(),
    update_question_config_body: body,
};

update_question_config(&configuration, params).await?;
[inline-code-end]