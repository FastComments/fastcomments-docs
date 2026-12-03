## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| create_question_config_body | models::CreateQuestionConfigBody | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreateQuestionConfigResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_question_config_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_question_config'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn create_poll_for_tenant() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let condition = models::QuestionCondition {
        field: Some("answer".to_string()),
        operator: Some(models::QuestionConditionOperator::Equals),
        value: Some(serde_json::json!("yes")),
    };

    let sub_question = models::SubQuestionCondition {
        question_id: Some("q-002".to_string()),
        condition: Some(condition),
    };

    let custom_option = models::CreateQuestionConfigBodyCustomOptionsInner {
        label: Some("How satisfied are you?".to_string()),
        question_type: Some("single_choice".to_string()),
        options: Some(vec![
            "Very satisfied".to_string(),
            "Neutral".to_string(),
            "Dissatisfied".to_string(),
        ]),
        required: Some(true),
        sub_questions: Some(vec![sub_question]),
        ..Default::default()
    };

    let body = models::CreateQuestionConfigBody {
        name: Some("reader-feedback-poll".to_string()),
        title: Some("Article Feedback".to_string()),
        description: Some("Tell us what you think about this article".to_string()),
        questions: Some(vec![custom_option]),
        ..Default::default()
    };

    let params = CreateQuestionConfigParams {
        tenant_id: "acme-corp-tenant".to_string(),
        create_question_config_body: body,
    };

    let response: CreateQuestionConfigResponse =
        create_question_config(&configuration, params).await?;

    if let Some(config) = response.question_config {
        println!("Created question config: {}", config.id.unwrap_or_default());
    }

    Ok(())
}
[inline-code-end]