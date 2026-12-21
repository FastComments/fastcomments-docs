[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dieser API-Endpunkt bietet die Möglichkeit, einen einzelnen Kommentar zu aktualisieren.

Hinweise:

- Diese API kann das Kommentar-Widget bei Bedarf „live" aktualisieren (dies erhöht die Basis-`creditsCost` von `1` auf `2`).
  - Dies kann die Migration von Kommentaren zwischen Seiten „live" ermöglichen (durch Änderung von `urlId`).
  - Migrationen kosten zusätzliche `2` Credits, da Seiten vorausberechnet werden und dies CPU-intensiv ist.
- Anders als bei der Create-API werden durch diese API KEINE Benutzerobjekte in unserem System automatisch erstellt, wenn eine E-Mail angegeben wird.
- Über diese API aktualisierte Kommentare können bei Bedarf weiterhin auf Spam überprüft werden.
- Konfigurationen wie die maximale Kommentarlänge, sofern über die Admin-Seite „Customization Rule" konfiguriert, gelten auch hier.
- Um Benutzern die Aktualisierung ihres Kommentartexts zu ermöglichen, können Sie einfach `comment` im Request-Body angeben. Wir generieren das daraus resultierende `commentHTML`.
  - Wenn Sie sowohl `comment` als auch `commentHTML` angeben, generieren wir das HTML nicht automatisch.
  - Wenn der Benutzer in seinem neuen Text Erwähnungen oder Hashtags hinzufügt, werden diese weiterhin wie bei der `POST`-API verarbeitet.
- Beim Aktualisieren von `commenterEmail` an einem Kommentar ist es am besten, auch `userId` anzugeben. Andernfalls müssen Sie sicherstellen, dass der Benutzer mit dieser E-Mail zu Ihrem Tenant gehört, da die Anfrage sonst fehlschlägt.  
- Wenn der Zielkommentar gesperrt ist (`isLocked: true`), wird die Anfrage mit `code: 'locked'` abgelehnt. Entsperren Sie den Kommentar zuerst, aktualisieren Sie ihn und sperren Sie ihn bei Bedarf erneut.


[inline-code-attrs-start title = 'Minimales Kommentar-PATCH-cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktur der Kommentar-PATCH-Anfrage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktur der Kommentar-PATCH-Antwort'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]