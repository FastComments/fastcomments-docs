## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenant_id | String | Sí |  |
| create_tenant_user_body | models::CreateTenantUserBody | Sí |  |

## Respuesta

Devuelve: [`CreateTenantUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_tenant_user_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_tenant_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let body = models::CreateTenantUserBody {
    username: Some(String::from("jane.doe")),
    email: Some(String::from("jane.doe@acme-corp.com")),
    password: Some(String::from("S3cureP@ss!")),
    display_name: Some(String::from("Jane Doe")),
    role: Some(String::from("admin")),
    notes: Some(String::from("Cuenta de administrador del sitio")),
};

let params = CreateTenantUserParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_tenant_user_body: body,
};

match create_tenant_user(&configuration, params).await {
    Ok(response) => {
        if let Some(user) = response.user {
            println!("Usuario creado: {}", user.id);
        }
    }
    Err(error) => {
        eprintln!("Error al crear el usuario del tenant: {}", error);
    }
}
[inline-code-end]