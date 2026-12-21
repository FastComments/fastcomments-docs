[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Ta trasa umożliwia usunięcie `TenantUser` po identyfikatorze.

Usunięcie komentarzy użytkownika jest możliwe za pomocą parametru zapytania `deleteComments`. Zauważ, że jeśli jest on ustawiony na true:

1. Wszystkie komentarze użytkownika zostaną usunięte na żywo.
2. Wszystkie __potomne__ (obecnie osierocone) komentarze zostaną usunięte lub zanonimizowane w zależności od konfiguracji strony powiązanej z każdym komentarzem. Na przykład, jeśli tryb usuwania wątku to "anonymize", odpowiedzi pozostaną, a komentarze użytkownika zostaną zanonimizowane. Dotyczy to tylko sytuacji, gdy `commentDeleteMode` ma wartość `Remove` (wartość domyślna).
3. `creditsCost` staje się `10`.

### Zanonimizowane komentarze

Możesz zachować komentarze użytkownika, ale po prostu je zanonimizować, ustawiając `commentDeleteMode=1`.

Jeśli komentarze użytkownika zostaną zanonimizowane, następujące wartości zostaną ustawione na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` i `isDeletedUser` zostaną ustawione na `true`.

Podczas renderowania widżet komentarzy użyje `DELETED_USER_PLACEHOLDER` (domyślnie: "[deleted]") jako nazwy użytkownika oraz `DELETED_CONTENT_PLACEHOLDER` jako treści komentarza. Można je dostosować za pomocą interfejsu Widget Customization UI.

### Przykłady

[inline-code-attrs-start title = 'Przykład cURL usuwania TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania usuwania TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odpowiedzi usuwania TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]