## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| skip | f64 | 否 |  |

## 回應

回傳：[`GetQuestionConfigsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_configs_response.rs)

## 範例

[inline-code-attrs-start title = 'get_question_configs 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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