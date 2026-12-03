## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |
| id | String | 예 |  |
| title | String | 아니요 |  |
| sso | String | 아니요 |  |

## 응답

반환값: `CreateV1PageReact`

## 예제

[inline-code-attrs-start title = 'create_v2_page_react 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = CreateV2PageReactParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/article".to_string(),
    id: "page-9821".to_string(),
    title: Some("Company News: Q4 Update".to_string()),
    sso: Some("sso-token-9f8b7c6d".to_string()),
};

let created_page = create_v2_page_react(&configuration, params).await?;
println!("Created page: {:?}", created_page.id);
[inline-code-end]