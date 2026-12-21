[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dit API-endpoint biedt de mogelijkheid om een reactie te verwijderen.

Opmerkingen:

- Deze API kan de reactie-widget desgewenst "live" bijwerken (dit verhoogt `creditsCost` van `1` naar `2`).
- Deze API verwijdert alle onderliggende reacties.
- Als de doelreactie is vergrendeld (`isLocked: true`), wordt het verzoek afgewezen met `code: 'locked'`. Ontgrendel eerst de reactie en verwijder deze daarna.

[inline-code-attrs-start title = 'Comment DELETE cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Comment DELETE Verzoekstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** De gebruiker die de update uitvoert. Kan desgewenst worden gebruikt om te controleren of deze de reactie mag verwijderen.  **/
    contextUserId?: string
	/** Of de reactie "live" moet worden verwijderd voor gebruikers die instanties van de reactie-widget met dezelfde urlId bekijken. LET OP: Verdubbelt de creditkosten van 1 naar 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Comment DELETE Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Inbegrepen bij fout. **/
    reason?: string
}
[inline-code-end]