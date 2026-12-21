[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Denne rute giver mulighed for at fjerne en `TenantUser` via id.

Det er muligt at slette brugerens kommentarer via `deleteComments` query-parameteren. Bemærk, at hvis denne er true:

1. Alle brugerens kommentarer slettes live.
2. Alle __underordnede__ (nu forældreløse) kommentarer slettes eller anonymiseres baseret på hver kommentars tilknyttede sidekonfiguration. For eksempel, hvis trådsletningstilstanden er "anonymize", forbliver svarene, og brugerens kommentarer anonymiseres. Dette gælder kun, når `commentDeleteMode` er `Remove` (standardværdien).
3. `creditsCost` bliver `10`.

### Anonymiserede kommentarer

Du kan beholde brugerens kommentarer, men blot anonymisere dem ved at sætte `commentDeleteMode=1`.

Hvis brugerens kommentarer anonymiseres, sættes følgende værdier til null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` og `isDeletedUser` sættes til `true`.

Ved rendering vil kommentar-widgetten bruge `DELETED_USER_PLACEHOLDER` (standard: "[deleted]") som brugerens navn og `DELETED_CONTENT_PLACEHOLDER` for kommentaren. Disse kan tilpasses via Widget Customization UI.

### Eksempler

[inline-code-attrs-start title = 'cURL-eksempel på fjernelse af TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Anmodningsstruktur for fjernelse af TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Svarstruktur for fjernelse af TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]