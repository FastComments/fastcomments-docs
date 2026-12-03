Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant-id, een API-sleutel die direct werkt tegen de REST API en de
MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie je werkt: door deze te openen
terwijl je bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde accounts, en hun sleutels, worden
72 uur na aanmaak verwijderd. Tot het account is geclaimd gelden de standaard proeflimieten.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Nee |  |

## Antwoord

Retourneert: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'createAgentTenant Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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