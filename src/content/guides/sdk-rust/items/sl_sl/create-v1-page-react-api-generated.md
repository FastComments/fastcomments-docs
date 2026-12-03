## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| title | String | Ne |  |
| sso | String | Ne |  |

## Odgovor

Vrne: `CreateV1PageReact`

## Primer

[inline-code-attrs-start title = 'Primer create_v1_page_react'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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