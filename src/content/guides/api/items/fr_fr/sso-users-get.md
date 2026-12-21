[api-resource-header-start name = 'SSOUser'; route = 'GET /api/v1/sso-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route renvoie les utilisateurs SSO par pages de `100`. La pagination est fournie par le paramètre `skip`. Les utilisateurs sont triés par `signUpDate` et `id`.

Le coût est basé sur le nombre d'utilisateurs SSO renvoyés, à raison de `1 crédit par 30` utilisateurs SSO renvoyés, avec un minimum de `1`.

[inline-code-attrs-start title = 'Exemple cURL SSOUsers'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/sso-users?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse SSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    users: SSOUser[]
}
[inline-code-end]