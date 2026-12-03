## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetQuestionResultResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_result_response.rs)

## 예제

[inline-code-attrs-start title = 'get_question_result 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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