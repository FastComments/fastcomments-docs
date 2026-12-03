## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| title | String | Nee |  |
| sso | String | Nee |  |

## Response

Geeft terug: `CreateV1PageReact`

## Voorbeeld

[inline-code-attrs-start title = 'create_v1_page_react Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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