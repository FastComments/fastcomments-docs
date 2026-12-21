[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Ta pot omogoča odstranitev `TenantUser` po id.

Brisanje uporabnikovih komentarjev je mogoče prek parametra poizvedbe `deleteComments`. Upoštevajte, da če je ta true:

1. Vsi komentarji uporabnika bodo izbrisani v živo.
2. Vsi __podrejeni__ (zdaj osiroteli) komentarji bodo izbrisani ali anonimizirani glede na konfiguracijo strani, povezano s posameznim komentarjem. Na primer, če je način brisanja niti "anonymize", bodo odgovori ostali, uporabnikovi komentarji pa bodo anonimizirani. To velja samo, kadar je `commentDeleteMode` nastavljen na `Remove` (privzeta vrednost).
3. `creditsCost` postane `10`.

### Anonimizirani komentarji

Komentarje uporabnika lahko ohranite in jih preprosto anonimizirate z nastavitvijo `commentDeleteMode=1`.

Če so komentarji uporabnika anonimizirani, so naslednje vrednosti nastavljene na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` in `isDeletedUser` sta nastavljena na `true`.

Pri izrisu uporabniški vidget komentarjev uporabi `DELETED_USER_PLACEHOLDER` (privzeto: "[deleted]") za ime uporabnika in `DELETED_CONTENT_PLACEHOLDER` za komentar. Te vrednosti je mogoče prilagoditi prek uporabniškega vmesnika za prilagoditev vidgetov.

### Primeri

[inline-code-attrs-start title = 'Primer cURL zahtevka za odstranitev TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtevka za odstranitev TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora za odstranitev TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]