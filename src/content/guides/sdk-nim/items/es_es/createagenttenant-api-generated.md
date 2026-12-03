Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita una clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona inmediatamente contra la API REST y el
servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla
con la sesión iniciada en FastComments, la cuenta queda asociada a él. Las cuentas no reclamadas, y sus claves, se
eliminan 72 horas después de su creación. Hasta que se reclame, la cuenta tiene los límites estándar de prueba.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | No |  |

## Respuesta

Devuelve: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createAgentTenant(
  createAgentTenantBody = CreateAgentTenantBody(
    tenantName = "acme-corp",
    adminEmail = "admin@acmecorp.com"
  )
)

if response.isSome:
  let tenant = response.get()
  echo "Tenant created: ", tenant.repr
else:
  echo "Failed to create tenant: ", httpResponse.status
[inline-code-end]