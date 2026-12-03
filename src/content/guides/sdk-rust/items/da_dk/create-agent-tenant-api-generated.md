Opretter en ny prøvekonto for en AI-agent uden menneskelig tilmelding. Der kræves ingen API-nøgle for at kalde dette.

Svaret indeholder tenant-id'et, en API-nøgle der fungerer med det samme mod REST API'en og MCP-serveren, samt en claim-URL. Giv claim-URL'en til det menneske, du arbejder for: når den åbnes, mens man er logget ind på FastComments, tilknyttes kontoen til denne person. Ikke-claimede konti og deres nøgler slettes 72 timer efter oprettelse. Indtil kontoen claimes, gælder de standard begrænsninger for prøvekonti.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Ja |  |

## Svar

Returnerer: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Eksempel

[inline-code-attrs-start title = 'create_agent_tenant Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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