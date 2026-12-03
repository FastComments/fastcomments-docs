## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| create_question_result_body | models::CreateQuestionResultBody | Da |  |

## Odgovor

Vraća: [`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_question_result_response.rs)

## Primjer

[inline-code-attrs-start title = 'create_question_result primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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