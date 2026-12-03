Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den
MCP-Server funktioniert, sowie eine Claim-URL. Übergeben Sie die Claim-URL an den Menschen, für den Sie arbeiten: Wenn sie geöffnet wird, während man bei FastComments angemeldet ist, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden
72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten für das Konto die standardmäßigen Testlimits.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Nein |  |

## Antwort

Gibt zurück: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Beispiel

[inline-code-attrs-start title = 'createAgentTenant Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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