[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta omogućuje uklanjanje jednog SSO korisnika prema njegovom id-u.

Imajte na umu da će ponovno učitavanje widgeta za komentare s payloadom za ovog korisnika jednostavno neprimjetno ponovno stvoriti korisnika.

Brisanje korisnikovih komentara moguće je putem `deleteComments` query parametra. Imajte na umu da je ako je ovo true:

1. Svi korisnikovi komentari bit će izbrisani uživo.
2. Svi __child__ (sada siročad) komentari bit će izbrisani ili anonimizirani ovisno o konfiguraciji stranice povezane s each komentarom. Na primjer, ako je način brisanja niti "anonymize", odgovori će ostati, a korisnikovi komentari bit će anonimizirani. Ovo vrijedi samo kada je `commentDeleteMode` `Remove` (zadana vrijednost).
3. `creditsCost` postaje `2`.

### Anonimizirani komentari

Možete zadržati korisnikove komentare, ali ih jednostavno anonimizirati postavljanjem `commentDeleteMode=1`.

Ako su korisnikovi komentari anonimizirani, sljedeće vrijednosti postavljaju se na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` i `isDeletedUser` postavljaju se na `true`.

Prilikom prikazivanja, widget za komentare koristit će `DELETED_USER_PLACEHOLDER` (zadano: "[deleted]") za korisničko ime i `DELETED_CONTENT_PLACEHOLDER` za komentar. Ovo se može prilagoditi putem Widget Customization UI-ja.

### Primjeri

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za uklanjanje SSOUsera'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za uklanjanje SSOUsera'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora za uklanjanje SSOUsera'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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