## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| url_id | String | Yes |  |
| title | String | No |  |
| sso | String | No |  |

## Response

Returns: `CreateV1PageReact`

## Example

[inline-code-attrs-start title = 'create_v1_page_react Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = CreateV1PageReactParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/industry-reports"),
    title: Some(String::from("Industry Reports")),
    sso: Some(String::from("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.user-token")),
};

let created_page: CreateV1PageReact = create_v1_page_react(&configuration, params).await?;
[inline-code-end]
