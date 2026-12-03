## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| create_moderator_body | models::CreateModeratorBody | Sí |  |

## Respuesta

Devuelve: [`CreateModeratorResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_moderator_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_moderator'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let create_moderator_body = models::CreateModeratorBody {
    email: String::from("jane.doe@acme-corp.com"),
    name: Some(String::from("Jane Doe")),
    password: Some(String::from("S3cureP@ssw0rd!")),
    verify_url_root: Some(String::from("https://acme-corp.com/comments")),
};

let params = CreateModeratorParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_moderator_body,
};

let response: CreateModeratorResponse = create_moderator(&configuration, params).await?;

if response.status == models::ApiStatus::Success {
    let moderator = response.moderator.unwrap();
    println!("Created moderator: {}", moderator.email);
}
[inline-code-end]