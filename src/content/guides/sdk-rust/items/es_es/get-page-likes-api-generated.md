Recuento de "me gusta" de una página, opcionalmente con los usuarios que le dieron "me gusta".

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| url_id | String | Sí |  |
| include_user_info | models::PageReactIncludeUserInfo | No |  |

## Respuesta

Devuelve: [`GetPageLikesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_likes_api_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_page_likes'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPageLikesParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/article-rust-1-85-release"),
    include_user_info: Some(models::PageReactIncludeUserInfo::Yes),
};

let response: GetPageLikesApiResponse = get_page_likes(configuration, params).await?;

let like_count = response.like_count;
let users: &[models::PageReactUser] = response.users.as_slice();

println!("Total likes: {}", like_count);
for user in users {
    println!("Liked by: {}", user.name);
}
[inline-code-end]