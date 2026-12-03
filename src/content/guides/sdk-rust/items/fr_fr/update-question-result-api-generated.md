## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| id | String | Oui |  |
| update_question_result_body | models::UpdateQuestionResultBody | Oui |  |

## Réponse

Retourne : [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple de update_question_result'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn mark_question_resolved(
    configuration: &configuration::Configuration,
) -> Result<(), Error> {
    let params = UpdateQuestionResultParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("question-8f3a2b1c"),
        update_question_result_body: models::UpdateQuestionResultBody {
            status: Some(models::ApiStatus::Resolved),
        },
    };

    let response: ApiEmptyResponse =
        update_question_result(configuration, params).await?;

    println!("Question updated successfully: {:?}", response);
    Ok(())
}
[inline-code-end]