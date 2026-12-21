[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dieser API-Endpunkt bietet die Möglichkeit, einen Kommentar zu löschen.

Hinweise:

- Diese API kann das Kommentar-Widget auf Wunsch „live" aktualisieren (dies erhöht `creditsCost` von `1` auf `2`).
- Diese API löscht alle untergeordneten Kommentare.
- Wenn der Ziel-Kommentar gesperrt ist (`isLocked: true`), wird die Anfrage mit `code: 'locked'` abgelehnt. Entsperren Sie den Kommentar zuerst und löschen Sie ihn dann.

[inline-code-attrs-start title = 'cURL-Beispiel für Kommentar-DELETE'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Anfragestruktur für Kommentar-DELETE'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** The user doing the update. If desired can be used to check that they can delete the comment.  **/
    contextUserId?: string
	/** Whether the comment should be deleted "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Antwortstruktur für Kommentar-DELETE'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]