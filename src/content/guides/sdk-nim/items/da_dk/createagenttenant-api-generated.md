Opretter en ny prøvekonto til en AI-agent uden menneskelig tilmelding. Der kræves ingen API-nøgle for at kalde dette.

Svaret indeholder tenant-id'et, en API-nøgle, der fungerer med det samme mod REST API'en og MCP-serveren, samt en claim-URL. Giv claim-URL'en til den person, du arbejder for: når den åbnes, mens man er logget ind på FastComments, tilknyttes kontoen til denne person. Ikke-claimede konti, og deres nøgler, slettes 72 timer efter oprettelse. Indtil kontoen claimes, gælder de standard begrænsninger for prøvekonti.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Nej |  |

## Svar

Returnerer: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Eksempel

[inline-code-attrs-start title = 'createAgentTenant Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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