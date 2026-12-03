## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| create_question_result_body | models::CreateQuestionResultBody | Sí |  |

## Respuesta

Devuelve: [`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_question_result_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_question_result'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let create_question_result_body = models::CreateQuestionResultBody {
    question_id: Some("qst_102938475".to_string()),
    answer: Some("The integration guide resolved my issue.".to_string()),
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