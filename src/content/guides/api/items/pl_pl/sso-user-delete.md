[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta trasa umożliwia usunięcie pojedynczego użytkownika SSO na podstawie jego identyfikatora.

Zauważ, że ponowne załadowanie widżetu komentarzy z danymi (payload) dla tego użytkownika po prostu odtworzy go bezproblemowo.

Usunięcie komentarzy użytkownika jest możliwe za pomocą parametru zapytania `deleteComments`. Zauważ, że jeśli jest to prawda (true):

1. Wszystkie komentarze użytkownika zostaną usunięte na żywo.
2. Wszystkie __potomne__ (obecnie osierocone) komentarze zostaną usunięte lub zanonimizowane w zależności od konfiguracji strony powiązanej z każdym komentarzem. Na przykład, jeśli tryb usuwania wątku to "anonymize", odpowiedzi pozostaną, a komentarze użytkownika zostaną zanonimizowane. Dotyczy to tylko sytuacji, gdy `commentDeleteMode` ma wartość `Remove` (wartość domyślna).
3. `creditsCost` staje się `2`.

### Zanonimizowane komentarze

Możesz zachować komentarze użytkownika, ale po prostu je zanonimizować, ustawiając `commentDeleteMode=1`.

Jeśli komentarze użytkownika zostały zanonimizowane, następujące wartości są ustawiane na null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` i `isDeletedUser` są ustawiane na `true`.

Podczas renderowania widżet komentarzy użyje `DELETED_USER_PLACEHOLDER` (domyślnie: "[deleted]") jako nazwy użytkownika oraz `DELETED_CONTENT_PLACEHOLDER` dla komentarza. Można je dostosować za pomocą interfejsu Widget Customization UI.

### Przykłady

[inline-code-attrs-start title = 'Przykład cURL usuwania SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania usuwania SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odpowiedzi usuwania SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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