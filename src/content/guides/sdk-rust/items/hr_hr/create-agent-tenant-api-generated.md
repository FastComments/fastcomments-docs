Stvara novi probni račun za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID stanara (tenant id), API ključ koji odmah radi s REST API-jem i MCP poslužiteljem, te URL za preuzimanje računa. Dajte URL za preuzimanje osobi za koju radite: njezino otvaranje dok ste prijavljeni u FastComments povezuje račun s tom osobom. Nepreuzeti računi i njihovi ključevi brišu se 72 sata nakon stvaranja. Dok se ne preuzme, račun ima standardna ograničenja probnog razdoblja.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Da |  |

## Odgovor

Vraća: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Primjer

[inline-code-attrs-start title = 'create_agent_tenant primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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