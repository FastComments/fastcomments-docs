## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| skip | f64 | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetQuestionConfigsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_question_configs_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_question_configs उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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