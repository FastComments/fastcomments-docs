## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| url_id | String | Yes |  |
| id | String | Yes |  |
| title | String | No |  |
| sso | String | No |  |

## Response

Returns: `CreateV1PageReact`

## Example

[inline-code-attrs-start title = 'create_v2_page_react Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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
