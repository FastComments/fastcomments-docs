## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| id | String | Da |  |
| update_question_result_body | models::UpdateQuestionResultBody | Da |  |

## Odgovor

Vraća: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Primjer

[inline-code-attrs-start title = 'update_question_result primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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