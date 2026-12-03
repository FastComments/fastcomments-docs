Kreira novi probni nalog za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID tenanta, API ključ koji odmah radi sa REST API-jem i MCP serverom, kao i URL za preuzimanje naloga. Dajte URL za preuzimanje osobi za koju radite: njegovo otvaranje dok je prijavljen na FastComments povezuje nalog sa njim. Nepreuzeti nalozi, zajedno sa svojim ključevima, brišu se 72 sata nakon kreiranja. Dok se ne preuzme, nalog ima standardna ograničenja probnog perioda.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ne |  |

## Odgovor

Vraća: [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Primer

[inline-code-attrs-start title = 'createAgentTenant Primer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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