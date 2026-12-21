[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dieser API-Endpunkt bietet die Möglichkeit, Kommentare zu erstellen.

Häufige Anwendungsfälle sind benutzerdefinierte Benutzeroberflächen, Integrationen oder Importe.

Hinweise:

- Diese API kann das Kommentar-Widget bei Bedarf „live" aktualisieren (dies erhöht `creditsCost` von `1` auf `2`).
- Diese API erstellt automatisch Benutzerobjekte in unserem System, wenn eine E-Mail-Adresse angegeben wird.
- Der Versuch, zwei Kommentare mit unterschiedlichen E-Mail-Adressen, aber demselben Benutzernamen zu speichern, führt bei dem zweiten Kommentar zu einem Fehler.
- Wenn Sie `parentId` angeben und ein untergeordneter Kommentar `notificationSentForParent` als false hat, **senden wir Benachrichtigungen für den übergeordneten Kommentar**. Dies geschieht stündlich (wir bündeln die Benachrichtigungen, um die Anzahl der gesendeten E-Mails zu verringern).
- Wenn Sie beim Erstellen von Benutzern Willkommens-E-Mails oder E-Mails zur Kommentarverifizierung senden möchten, setzen Sie `sendEmails` in den Abfrageparametern auf `true`.
- Über diese API erstellte Kommentare erscheinen in den Analytics- und Moderationsseiten der Admin-App.
- „Schimpfwörter" werden weiterhin in den Namen der Kommentatoren und im Kommentartext maskiert, wenn die Einstellung aktiviert ist.
- Über diese API erstellte Kommentare können bei Bedarf weiterhin auf Spam überprüft werden.
- Konfigurationen wie die maximale Kommentarlänge, sofern über die Admin-Seite der Anpassungsregeln konfiguriert, gelten auch hier.

Die minimalen Daten, die für die Übermittlung erforderlich sind, damit der Kommentar im Kommentar-Widget angezeigt wird, sind wie folgt:

[inline-code-attrs-start title = 'Minimales Kommentar-POST cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

Eine realistischere Anfrage könnte wie folgt aussehen:

[inline-code-attrs-start title = 'Kommentar-POST cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktur der Kommentar-POST-Anfrage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktur der Kommentar-POST-Antwort'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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