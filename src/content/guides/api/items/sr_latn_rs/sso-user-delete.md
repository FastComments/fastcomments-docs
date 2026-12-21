[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta omogućava uklanjanje jednog SSO korisnika prema njegovom id-u.

Imajte na umu da će ponovno učitavanje comment widget-a sa payload-om za ovog korisnika jednostavno ponovo kreirati korisnika bez prekida.

Brisanje korisničkih komentara je moguće putem `deleteComments` query parametra. Imajte na umu da ako je ovo true:

1. Svi komentari korisnika će biti obrisani uživo.
2. Svi __child__ (sada orphan) komentari će biti obrisani ili anonimizirani na osnovu konfiguracije stranice povezane sa svakim komentarom. Na primer, ako je thread deletion mode "anonymize", odgovori će ostati, a korisnički komentari će biti anonimizirani. Ovo važi samo kada je `commentDeleteMode` `Remove` (podrazumevana vrednost).
3. `creditsCost` postaje `2`.

### Anonimizirani komentari

Možete zadržati korisničke komentare, ali ih jednostavno anonimizirati postavljanjem `commentDeleteMode=1`.

Ako su korisnički komentari anonimizirani, sledeće vrednosti se postavljaju na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` i `isDeletedUser` se postavljaju na `true`.

Prilikom renderovanja, comment widget će koristiti `DELETED_USER_PLACEHOLDER` (podrazumevano: "[deleted]") za ime korisnika i `DELETED_CONTENT_PLACEHOLDER` za komentar. Ovo se može prilagoditi putem Widget Customization UI-ja.

### Primeri

[inline-code-attrs-start title = 'Primer cURL zahteva za uklanjanje SSOUser-a'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za uklanjanje SSOUser-a'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora za uklanjanje SSOUser-a'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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