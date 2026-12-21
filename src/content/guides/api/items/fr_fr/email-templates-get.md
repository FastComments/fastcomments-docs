[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette API utilise la pagination, fournie par le paramètre de requête `page`. Les EmailTemplates sont renvoyés par pages de `100`, triés par `createdAt` puis par `id`.

Le coût est basé sur le nombre de modèles d'e-mail renvoyés, soit `1 crédit pour 10` modèles d'e-mail renvoyés, avec un minimum de `1`.

[inline-code-attrs-start title = 'Exemple cURL EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** La page à récupérer, à partir de 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inclus en cas d'échec. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]