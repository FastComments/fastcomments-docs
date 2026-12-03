## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| id | String | Da |  |

## Odgovor

Vraća: [`GetQuestionResultResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_result_response.rs)

## Primjer

[inline-code-attrs-start title = 'get_question_result primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetQuestionResultParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("poll-8932-user-satisfaction"),
};

match get_question_result(&configuration, params).await {
    Ok(GetQuestionResultResponse { status: ApiStatus::SUCCESS, question_result }) => {
        if let Some(result) = question_result {
            println!("Question results: {:?}", result);
        } else {
            println!("No question result returned");
        }
    }
    Ok(response) => println!("Request returned non-success status: {:?}", response.status),
    Err(error) => eprintln!("Failed to fetch question result: {}", error),
}
[inline-code-end]