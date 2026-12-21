[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne rute giver mulighed for at fjerne en enkelt SSO-bruger via dennes id.

Bemærk, at hvis kommentar-widgetten indlæses igen med en payload for denne bruger, vil brugeren blot blive genskabt problemfrit.

Det er muligt at slette brugerens kommentarer via query-parameteren `deleteComments`. Bemærk, at hvis denne er true:

1. Alle brugerens kommentarer slettes live.
2. Alle __underordnede__ (nu forældreløse) kommentarer slettes eller anonymiseres baseret på den tilknyttede sidekonfiguration for hver kommentar. Hvis trådsletningstilstanden f.eks. er "anonymize", forbliver svarene, og brugerens kommentarer anonymiseres. Dette gælder kun, når `commentDeleteMode` er `Remove` (standardværdien).
3. `creditsCost` bliver `2`.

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

[inline-code-attrs-start title = 'cURL-eksempel på fjernelse af SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Anmodningsstruktur for fjernelse af SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Svarstruktur for fjernelse af SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]