## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| skip | f64 | No |  |

## Risposta

Restituisce: [`GetQuestionConfigsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_configs_response.rs)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_question_configs'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetQuestionConfigsParams {
    tenant_id: String::from("acme-corp-tenant"),
    skip: Some(0.0),
};

let response: GetQuestionConfigsResponse = get_question_configs(&configuration, params).await?;

let status: &ApiStatus = &response.status;
let question_configs: &Vec<ApiQuestionConfig> = &response.question_configs;
[inline-code-end]