[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route permet de mettre à jour un seul `TenantUser`.

La mise à jour d'un `TenantUser` est soumise aux restrictions suivantes :

- La `signUpDate` ne peut pas être dans le futur.
- La `locale` doit faire partie de la liste des [Locales supportées](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- Le `username` doit être unique sur l'ensemble de FastComments.com. Si cela pose problème, nous vous suggérons d'utiliser SSO à la place.
- L'`email` doit être unique sur l'ensemble de FastComments.com. Si cela pose problème, nous vous suggérons d'utiliser SSO à la place.
- Vous ne pouvez pas mettre à jour le `tenantId` d'un utilisateur.

Nous pouvons mettre à jour un `TenantUser` comme suit :

[inline-code-attrs-start title = 'Exemple cURL de mise à jour d\'un TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de mise à jour d\'un TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de mise à jour d\'un TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]