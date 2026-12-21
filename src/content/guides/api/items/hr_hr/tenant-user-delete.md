[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Ova ruta omogućuje uklanjanje `TenantUser` objekta prema id-u.

Brisanje korisničkih komentara moguće je putem query parametra `deleteComments`. Imajte na umu da je ako je ovo true:

1. Svi korisnički komentari bit će izbrisani uživo.
2. Svi __podređeni__ (sada siročad) komentari bit će izbrisani ili anonimizirani na temelju konfiguracije stranice povezane s each komentarom. Na primjer, ako je način brisanja niti "anonymize", odgovori će ostati, a korisnički komentari bit će anonimizirani. Ovo vrijedi samo kada je `commentDeleteMode` `Remove` (zadana vrijednost).
3. `creditsCost` postaje `10`.

### Anonimizirani komentari

Možete zadržati korisničke komentare, ali ih jednostavno anonimizirati postavljanjem `commentDeleteMode=1`.

Ako su korisnički komentari anonimizirani, sljedeće vrijednosti postavljaju se na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` i `isDeletedUser` postavljaju se na `true`.

Prilikom renderiranja, widget za komentare koristit će `DELETED_USER_PLACEHOLDER` (zadano: "[deleted]") za korisničko ime i `DELETED_CONTENT_PLACEHOLDER` za komentar. Ove vrijednosti mogu se prilagoditi putem Widget Customization UI-ja.

### Primjeri

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za uklanjanje TenantUsera'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za uklanjanje TenantUsera'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora za uklanjanje TenantUsera'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]