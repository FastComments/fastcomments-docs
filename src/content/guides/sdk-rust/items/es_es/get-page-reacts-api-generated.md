Recuentos de reacciones personalizados para una página, opcionalmente con los usuarios que reaccionaron.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| url_id | String | Sí |  |
| include_user_info | models::PageReactIncludeUserInfo | No |  |

## Respuesta

Devuelve: [`GetPageReactsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_reacts_api_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_page_reacts'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPageReactsParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/announcements"),
    include_user_info: Some(models::PageReactIncludeUserInfo::True),
};

let response = get_page_reacts(&configuration, params).await?;

println!(
    "Total reacts: {}",
    response
        .page_reacts
        .as_ref()
        .map(|r| r.total_count.unwrap_or(0))
        .unwrap_or(0)
);
[inline-code-end]