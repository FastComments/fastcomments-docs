Crée un nouveau compte d'essai pour un agent IA sans inscription humaine. Aucune clé API n'est nécessaire pour appeler cette fonction.

La réponse contient l'identifiant du tenant, une clé API qui fonctionne immédiatement avec l'API REST et le
serveur MCP, ainsi qu'une URL de revendication. Donnez l'URL de revendication à l'humain pour lequel vous travaillez : l'ouvrir
tout en étant connecté à FastComments rattache le compte à cette personne. Les comptes non revendiqués, ainsi que leurs clés, sont
supprimés 72 heures après leur création. Tant que le compte n'est pas revendiqué, il est soumis aux limites standard de l'essai.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Oui |  |

## Réponse

Retourne : [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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