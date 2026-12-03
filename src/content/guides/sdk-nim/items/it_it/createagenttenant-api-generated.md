Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene l'id del tenant, una API key che funziona immediatamente con la REST API e il server MCP, e un URL di claim. Fornisci l'URL di claim alla persona per cui stai lavorando: aprendolo mentre è connessa a FastComments, l'account viene associato a lei. Gli account non rivendicati (unclaimed), e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Finché non viene rivendicato, l'account ha i limiti standard della prova.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | No |  |

## Risposta

Restituisce: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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