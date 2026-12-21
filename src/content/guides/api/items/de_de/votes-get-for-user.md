[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ermöglicht das Abrufen von Abstimmungen, die ein Benutzer für eine bestimmte `urlId` abgegeben hat. Nimmt eine `userId` entgegen, die ein beliebiger FastComments.com- oder `SSO User` sein kann.

Die Kosten basieren auf der Anzahl der zurückgegebenen Abstimmungen, mit `1 Credit pro 1000` zurückgegebenen Abstimmungen, mindestens jedoch `1`.

Dies ist nützlich, wenn Sie anzeigen möchten, ob ein Benutzer für einen Kommentar abgestimmt hat. Rufen Sie beim Abrufen von Kommentaren einfach gleichzeitig diese API für den Benutzer mit derselben `urlId` auf.

Wenn Sie anonymes Abstimmen verwenden, sollten Sie stattdessen `anonUserId` übergeben.

[inline-code-attrs-start title = 'Votes For User cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Votes For Anon User cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Beachten Sie, dass anonyme Abstimmungen in der Liste `appliedAuthorizedVotes` erscheinen. Sie gelten als autorisiert, da sie über die API mit einem API-Schlüssel erstellt wurden.

[inline-code-attrs-start title = 'Votes For User Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes For User Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]