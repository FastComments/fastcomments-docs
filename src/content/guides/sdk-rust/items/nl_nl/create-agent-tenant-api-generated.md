Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant id, een API-sleutel die direct werkt tegen de REST API en de
MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie je werkt: door deze te openen
terwijl je bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde accounts, en hun sleutels, worden
72 uur na aanmaking verwijderd. Tot het geclaimd is, gelden voor het account de standaard proeflimieten.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Yes |  |

## Response

Geeft terug: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'create_agent_tenant Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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