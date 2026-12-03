Stvara novi probni račun za AI agenta bez ljudske registracije. Za pozivanje ovog API-ja nije potreban API ključ.

Odgovor sadrži ID stanara (tenant id), API ključ koji odmah radi s REST API-jem i MCP poslužiteljem te URL za preuzimanje računa. Dajte URL za preuzimanje osobi za koju radite: otvaranjem URL-a dok ste prijavljeni u FastComments račun se povezuje s tom osobom. Nepreuzeti računi i njihovi ključevi brišu se 72 sata nakon stvaranja. Do preuzimanja račun ima standardna ograničenja probnog razdoblja.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ne |  |

## Odgovor

Vraća: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Primjer

[inline-code-attrs-start title = 'Primjer createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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