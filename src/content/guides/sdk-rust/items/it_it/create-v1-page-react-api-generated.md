## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenant_id | String | Sì |  |
| url_id | String | Sì |  |
| title | String | No |  |
| sso | String | No |  |

## Risposta

Restituisce: `CreateV1PageReact`

## Esempio

[inline-code-attrs-start title = 'Esempio di create_v1_page_react'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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