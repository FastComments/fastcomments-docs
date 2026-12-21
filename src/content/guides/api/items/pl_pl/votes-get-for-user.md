[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Umożliwia pobieranie głosów oddanych przez użytkownika dla danego `urlId`. Przyjmuje `userId`, którym może być dowolny użytkownik FastComments.com lub `SSO User`.

Koszt zależy od liczby zwróconych głosów i wynosi `1 kredyt za 1000` zwróconych głosów, z minimum `1`.

Jest to przydatne, jeśli chcesz pokazać, czy użytkownik zagłosował na komentarz. Podczas pobierania komentarzy wystarczy jednocześnie wywołać to API dla użytkownika z tym samym `urlId`.

Jeśli korzystasz z anonimowego głosowania, zamiast tego powinieneś przekazać `anonUserId`.

[inline-code-attrs-start title = 'Przykład cURL głosów dla użytkownika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Przykład cURL głosów dla użytkownika anonimowego'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Zauważ, że głosy anonimowe pojawią się na liście `appliedAuthorizedVotes`. Są uważane za autoryzowane, ponieważ zostały utworzone przez API z kluczem API.

[inline-code-attrs-start title = 'Struktura żądania Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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