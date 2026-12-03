## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| id | String | Ja |  |
| title | String | Nee |  |
| sso | String | Nee |  |

## Response

Geeft terug: `CreateV1PageReact`

## Voorbeeld

[inline-code-attrs-start title = 'create_v2_page_react Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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