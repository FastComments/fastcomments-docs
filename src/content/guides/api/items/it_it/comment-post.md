[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questo endpoint API fornisce la possibilità di creare commenti.

I casi d'uso più comuni sono UI personalizzate, integrazioni o importazioni.

Note:

- Questa API può aggiornare il widget dei commenti "in tempo reale" se desiderato (questo aumenta `creditsCost` da `1` a `2`).
- Questa API creerà automaticamente gli oggetti utente nel nostro sistema se viene fornita l'email.
- Il tentativo di salvare due commenti con email diverse ma lo stesso nome utente genererà un errore per il secondo commento.
- Se si specifica `parentId`, e un commento figlio ha `notificationSentForParent` impostato su false, **invieremo le notifiche per il commento padre**. Questa operazione viene eseguita ogni ora (raggruppiamo le notifiche insieme per ridurre il numero di email inviate).
- Se si desidera inviare email di benvenuto durante la creazione degli utenti, o email di verifica dei commenti, impostare `sendEmails` su `true` nei parametri della query.
- I commenti creati tramite questa API appariranno nelle pagine Analytics e Moderazione dell'app di amministrazione.
- Le "parolacce" vengono comunque mascherate nei nomi dei commentatori e nel testo dei commenti se l'impostazione è attivata.
- I commenti creati tramite questa API possono comunque essere verificati per lo spam se desiderato.
- La configurazione come la lunghezza massima dei commenti, se configurata tramite la pagina di amministrazione Customization Rule, si applicherà anche qui.

I dati minimi richiesti per l'invio, affinché il commento appaia nel widget, sono i seguenti:

[inline-code-attrs-start title = 'Esempio cURL minimo di POST per un commento'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

Una richiesta più realistica potrebbe apparire così:

[inline-code-attrs-start title = 'Esempio cURL di POST per un commento'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta POST per un commento'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta POST per un commento'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Included on failure. **/
    reason?: string
    /** The created comment. **/
    comment?: Comment
    /** The associated user, which may or may not have already existed. **/
    user?: User
}
[inline-code-end]