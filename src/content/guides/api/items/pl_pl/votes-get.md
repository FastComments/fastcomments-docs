[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Głosy muszą być pobierane za pomocą `urlId`.

Koszt zależy od liczby zwróconych głosów i wynosi `1 kredyt za 1000` zwróconych głosów, z minimum `1`.

### Rodzaje głosów

Istnieją trzy rodzaje głosów:

- Głosy uwierzytelnione, które są zastosowane do odpowiedniego komentarza. Możesz je tworzyć za pomocą tego API.
- Głosy uwierzytelnione, które są **oczekujące** na weryfikację, i tym samym nie zostały jeszcze zastosowane do komentarza. Są tworzone, gdy użytkownik korzysta z mechanizmu *login to vote* na FastComments.com.
- Głosy anonimowe, które są zastosowane do odpowiedniego komentarza. Są tworzone wraz z anonimowym komentowaniem.

Są one zwracane w osobnych listach w API, aby uniknąć nieporozumień.

[inline-code-attrs-start title = 'Przykład cURL dla głosów'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania głosów'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi głosów'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    /** Głosy autoryzowane i zweryfikowane, zastosowane do odpowiednich komentarzy. **/
    appliedAuthorizedVotes: Vote[]
    /** Głosy anonimowe, zastosowane do odpowiednich komentarzy. **/
    appliedAnonymousVotes: Vote[]
    /** Głosy oczekujące na weryfikację, jeszcze nie zastosowane do odpowiednich komentarzy. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Uwagi dotyczące głosów anonimowych

Zauważ, że głosy anonimowe utworzone za pomocą tego API pojawią się na liście `appliedAuthorizedVotes`. Są uznawane za autoryzowane, ponieważ zostały utworzone przez API z kluczem API.

Struktura `appliedAnonymousVotes` jest przeznaczona dla głosów utworzonych bez adresu e-mail, klucza API itp.