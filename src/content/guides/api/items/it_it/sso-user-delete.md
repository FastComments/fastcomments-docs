[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa route consente la rimozione di un singolo utente SSO tramite il suo id.

Si noti che ricaricando il widget dei commenti con un payload per questo utente, l'utente verrà semplicemente ricreato in modo trasparente.

È possibile eliminare i commenti dell'utente tramite il parametro di query `deleteComments`. Si noti che se questo è true:

1. Tutti i commenti dell'utente verranno eliminati in tempo reale.
2. Tutti i commenti __figli__ (ora orfani) verranno eliminati o anonimizzati in base alla configurazione della pagina associata a ciascun commento. Ad esempio, se la modalità di eliminazione del thread è "anonymize", le risposte rimarranno e i commenti dell'utente verranno anonimizzati. Questo si applica solo quando `commentDeleteMode` è `Remove` (il valore predefinito).
3. Il `creditsCost` diventa `2`.

### Commenti Anonimizzati

È possibile mantenere i commenti dell'utente ma semplicemente anonimizzarli impostando `commentDeleteMode=1`.

Se i commenti dell'utente vengono anonimizzati, i seguenti valori vengono impostati su null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` e `isDeletedUser` vengono impostati su `true`.

Durante il rendering, il widget dei commenti utilizzerà `DELETED_USER_PLACEHOLDER` (predefinito: "[deleted]") per il nome dell'utente e `DELETED_CONTENT_PLACEHOLDER` per il commento. Questi possono essere personalizzati tramite l'interfaccia di Personalizzazione del Widget.

### Esempi

[inline-code-attrs-start title = 'Esempio cURL di rimozione SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta di rimozione SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struttura della risposta di rimozione SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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