Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita ninguna clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona de inmediato contra la API REST y el servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla con la sesión iniciada en FastComments, la cuenta queda vinculada a él. Las cuentas no reclamadas, junto con sus claves, se eliminan 72 horas después de su creación. Hasta que se reclame, la cuenta tiene los límites estándar de la prueba.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Sí |  |

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateAgentTenantBody {
    name: Some("acme-corp-support".to_string()),
    domain: Some("support.acme-corp.com".to_string()),
    plan: Some("enterprise".to_string()),
    contact_email: Some("admin@acme-corp.com".to_string()),
    status: Some(models::ApiStatus::Active),
};

let params = CreateAgentTenantParams {
    create_agent_tenant_body: body,
};

let response: CreateAgentTenantResponse = create_agent_tenant(&configuration, params).await?;

println!("Agent tenant created: {:?}", response);
[inline-code-end]