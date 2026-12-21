[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze route biedt het verwijderen van een enkele SSO-gebruiker op basis van diens id.

Merk op dat het opnieuw laden van de comment-widget met een payload voor deze gebruiker de gebruiker naadloos opnieuw zal aanmaken.

Het verwijderen van de reacties van de gebruiker is mogelijk via de queryparameter `deleteComments`. Merk op dat als dit `true` is:

1. Alle reacties van de gebruiker worden live verwijderd.
2. Alle __child__-reacties (nu weesreacties) worden verwijderd of geanonimiseerd op basis van de paginaconfiguratie die aan elke reactie is gekoppeld. Als de thread-verwijdermodus bijvoorbeeld "anonymize" is, blijven de antwoorden bestaan en worden de reacties van de gebruiker geanonimiseerd. Dit geldt alleen wanneer `commentDeleteMode` `Remove` is (de standaardwaarde).
3. De `creditsCost` wordt `2`.

### Geanonimiseerde reacties

Je kunt de reacties van de gebruiker behouden maar eenvoudig anonimiseren door `commentDeleteMode=1` in te stellen.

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

[inline-code-attrs-start title = 'cURL-voorbeeld SSOUser-verwijdering'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Verzoekstructuur SSOUser-verwijdering'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Responsstructuur SSOUser-verwijdering'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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