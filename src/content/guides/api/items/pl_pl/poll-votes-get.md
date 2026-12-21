[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Wyświetla poszczególne głosy stojące za wynikami jednej ankiety, od najstarszych. Jeden kredyt za każde 100 zwróconych głosów.

Ankieta należy do komentarza, więc głosy są odczytywane dla jednej ankiety naraz, a `commentId` jest wymagane. Możesz zawęzić wyniki
za pomocą `voterId`, aby sprawdzić, jak głosowała jedna osoba, lub za pomocą `optionId`, aby wyświetlić wszystkich, którzy wybrali daną opcję.

Maksymalnie 1000 głosów jest zwracanych na jedno wywołanie. Użyj `skip`, aby stronicować dalej.

Ustawienie `privacy` ankiety jest respektowane: głosów w anonimowej ankiecie nie można odczytać, a żądanie kończy się błędem
`poll-anonymous`. Szczegóły znajdziesz w strukturze `PollVote`.

[inline-code-attrs-start title = 'Przykład cURL dla PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Zliczanie głosów na opcję

Nie musisz ich sumować, aby uzyskać wyniki - ankieta przechowuje własne liczniki. Odczytaj ankietę za pomocą
`GET /api/v1/polls/:commentId` i używaj tego API, gdy potrzebujesz wiedzieć, kto głosował.

### Każda ankieta na stronie

Nie ma listy głosów dla całej strony. Aby raportować dla całej strony, pobierz jej komentarze za pomocą
`GET /api/v1/comments`, które zwracają ankietę każdego komentarza wraz z jego licznikami, a następnie odczytaj głosy dla
ankiet, które Cię interesują.