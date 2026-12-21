[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Votes müssen über `urlId` abgerufen werden.

Die Kosten basieren auf der Anzahl der zurückgegebenen Votes, mit `1 Credit pro 1000` zurückgegebenen Votes und einem Minimum von `1`.

### Arten von Votes

Es gibt drei Arten von Votes:

- Authentifizierte Votes, die dem entsprechenden Kommentar zugewiesen werden. Diese können über diese API erstellt werden.
- Authentifizierte Votes, deren Verifizierung **aussteht** und die daher dem Kommentar noch nicht zugewiesen sind. Diese werden erstellt, wenn ein Benutzer den *Login zum Abstimmen*-Mechanismus von FastComments.com verwendet.
- Anonyme Votes, die dem entsprechenden Kommentar zugewiesen werden. Diese werden zusammen mit dem anonymen Kommentieren erstellt.

Diese werden in der API in separaten Listen zurückgegeben, um Verwirrung zu vermeiden.

[inline-code-attrs-start title = 'Votes cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Votes Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Anonymous votes, applied to their corresponding comments. **/
    appliedAnonymousVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Hinweise zu anonymen Votes

Beachten Sie, dass anonyme Votes, die über diese API erstellt wurden, in der Liste `appliedAuthorizedVotes` erscheinen. Sie gelten als autorisiert, da sie über die API mit einem API-Schlüssel erstellt wurden.

Die Struktur `appliedAnonymousVotes` ist für Votes, die ohne E-Mail, API-Schlüssel usw. erstellt wurden.