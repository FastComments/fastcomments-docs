Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den
MCP-Server funktioniert, sowie eine Claim-URL. Übergeben Sie die Claim-URL an den Menschen, für den Sie arbeiten: Wenn sie
bei FastComments angemeldet geöffnet wird, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden
72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten die standardmäßigen Testlimits.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Ja |  |

## Antwort

Gibt zurück: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Beispiel

[inline-code-attrs-start title = 'create_agent_tenant Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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