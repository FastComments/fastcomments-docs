Crée un nouveau compte d'essai pour un agent IA sans inscription humaine. Aucune clé API n'est nécessaire pour appeler cette méthode.

La réponse contient l'identifiant du tenant, une clé API qui fonctionne immédiatement avec l'API REST et le
serveur MCP, ainsi qu'une URL de revendication. Donnez l'URL de revendication à l'humain pour lequel vous travaillez : l'ouvrir
tout en étant connecté à FastComments rattache le compte à cette personne. Les comptes non revendiqués, ainsi que leurs clés, sont
supprimés 72 heures après leur création. Tant que le compte n'est pas revendiqué, il est soumis aux limites standard de l'essai.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Non |  |

## Réponse

Retourne : [`Option[CreateAgentTenantResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_agent_tenant_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de createAgentTenant'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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