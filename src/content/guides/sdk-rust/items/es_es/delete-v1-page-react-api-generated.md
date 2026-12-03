## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| url_id | String | Sí |  |
| sso | String | No |  |

## Respuesta

Devuelve: `CreateV1PageReact`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de delete_v1_page_react'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeleteV1PageReactParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/article-12345".to_string(),
    sso: Some("eyJhbGciOiJIUzI1NiJ9.user-session-token".to_string()),
};

let deleted_page_reaction = delete_v1_page_react(&configuration, params).await?;
println!("Page reaction deleted: {:?}", deleted_page_reaction);
[inline-code-end]