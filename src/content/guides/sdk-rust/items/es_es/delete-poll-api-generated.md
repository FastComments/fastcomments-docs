Elimina una encuesta de su comentario, junto con todos los votos emitidos en ella. El comentario en sí se deja intacto.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| comment_id | String | Sí |  |

## Respuesta

Devuelve: [`ApiEmptyResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_empty_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de delete_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = DeletePollParams {
    tenant_id: String::from("acme-corp-tenant"),
    comment_id: String::from("comment_a83f2b9c-4d1e-4f6a-8b2c-9e7d1f5a3c8b"),
};

let result = delete_poll(&configuration, params).await?;
[inline-code-end]