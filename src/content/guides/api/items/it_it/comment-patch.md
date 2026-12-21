[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questo endpoint API fornisce la possibilità di aggiornare un singolo commento.

Note:

- Questa API può aggiornare il widget dei commenti "in tempo reale" se desiderato (questo aumenta il `creditsCost` base da `1` a `2`).
  - Questo può rendere "live" la migrazione dei commenti tra pagine (modificando `urlId`).
  - Le migrazioni costano `2` crediti aggiuntivi poiché le pagine sono precalcolate e questo è intensivo per la CPU.
- A differenza dell'API di creazione, questa API NON creerà automaticamente oggetti utente nel nostro sistema se viene fornita l'email.
- I commenti aggiornati tramite questa API possono comunque essere verificati per lo spam se desiderato.
- Configurazioni come la lunghezza massima del commento, se configurate tramite la pagina di amministrazione delle Regole di Personalizzazione, si applicheranno anche qui.
- Per consentire agli utenti di aggiornare il testo del loro commento, è sufficiente specificare `comment` nel corpo della richiesta. Genereremo il `commentHTML` risultante.
  - Se definisci sia `comment` che `commentHTML`, non genereremo automaticamente l'HTML.
  - Se l'utente aggiunge menzioni o hashtag nel nuovo testo, verranno comunque elaborati come nell'API `POST`.
- Quando si aggiorna `commenterEmail` su un commento, è consigliabile specificare anche `userId`. In caso contrario, devi assicurarti che l'utente con questa email appartenga al tuo tenant, altrimenti la richiesta fallirà.  
- Se il commento di destinazione è bloccato (`isLocked: true`), la richiesta viene rifiutata con `code: 'locked'`. Sblocca prima il commento, aggiornalo, quindi ribloccalo se desiderato.


[inline-code-attrs-start title = 'Esempio minimo di richiesta PATCH cURL per un commento'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta PATCH per un commento'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** The user doing the update. If desired can be used to check that they can edit the comment.  **/
    contextUserId?: string
	/** Should we check if the new comment looks like spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta PATCH per un commento'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]