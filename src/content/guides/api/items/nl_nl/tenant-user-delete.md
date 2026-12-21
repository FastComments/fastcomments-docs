[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Deze route biedt het verwijderen van een `TenantUser` op basis van id.

Het verwijderen van de reacties van de gebruiker is mogelijk via de queryparameter `deleteComments`. Let op: als dit true is:

1. Alle reacties van de gebruiker worden live verwijderd.
2. Alle __child__ (nu wees) reacties worden verwijderd of geanonimiseerd op basis van de paginaconfiguratie die aan elke reactie is gekoppeld. Als bijvoorbeeld de thread-verwijderingsmodus "anonymize" is, blijven de antwoorden bestaan en worden de reacties van de gebruiker geanonimiseerd. Dit geldt alleen wanneer `commentDeleteMode` `Remove` is (de standaardwaarde).
3. De `creditsCost` wordt `10`.

### Geanonimiseerde reacties

Je kunt de reacties van de gebruiker behouden en ze simpelweg anonimiseren door `commentDeleteMode=1` in te stellen.

Als de reacties van de gebruiker geanonimiseerd zijn, worden de volgende waarden op null gezet:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` en `isDeletedUser` worden op `true` gezet.

Bij het renderen gebruikt de comment-widget `DELETED_USER_PLACEHOLDER` (standaard: "[deleted]") voor de naam van de gebruiker en `DELETED_CONTENT_PLACEHOLDER` voor de reactie. Deze kunnen worden aangepast via de Widget Customization UI.

### Voorbeelden

[inline-code-attrs-start title = 'TenantUser Verwijdering cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Verwijdering Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'TenantUser Verwijdering Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]