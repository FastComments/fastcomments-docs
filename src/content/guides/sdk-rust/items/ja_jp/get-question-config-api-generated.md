## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| id | String | はい |  |

## レスポンス

戻り値: [`GetQuestionConfigResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_config_response.rs)

## 例

[inline-code-attrs-start title = 'get_question_config の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetQuestionConfigParams {
    tenant_id: String::from("acme-corp-tenant"),
    id: String::from("q-8f3b2c1a"),
};

let question_config = get_question_config(&configuration, params).await?;

println!("Question: {}", question_config.question.unwrap_or_default());
println!("Status: {:?}", question_config.status);
[inline-code-end]