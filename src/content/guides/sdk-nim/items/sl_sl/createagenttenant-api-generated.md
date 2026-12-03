Ustvari nov preizkusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in MCP strežniku, ter URL za prevzem (claim URL). URL za prevzem posredujte človeku, za katerega delate: njegovo odpiranje, medtem ko je prijavljen v FastComments, poveže račun z njim. Neprevzeti računi in njihovi ključi se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve preizkusnega obdobja.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ne |  |

## Odgovor

Vrne: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Primer

[inline-code-attrs-start title = 'Primer createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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