Ustvari nov preizkusni račun za AI agenta brez človeške prijave. Za klic tega API-ja ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in
MCP strežniku, ter URL za prevzem računa. URL za prevzem posredujte človeku, za katerega delate: če ga odprete,
medtem ko ste prijavljeni v FastComments, se račun poveže z njim. Neprevzeti računi in njihovi ključi
se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve preizkusnega obdobja.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Da |  |

## Odgovor

Vrača: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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