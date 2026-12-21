[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten endpoint przenosi komentarze i strony z jednego `urlId` lub domeny do innego, tak samo jak [narzędzie migracji domen](/guide-migrations.html#migrating-domains) w panelu. Na jedno żądanie można wysłać do 100 migracji. Wykonują się one w podanej kolejności, więc migracja `a` do `b`, a następnie `b` do `c` działa poprawnie.

Każda migracja ma `type`:

- `urlId` przenosi stronę, której `urlId` jest dokładnie równy `from`. `post-1` nie pasuje do `post-10`.
- `domain` wyszukuje i zamienia `from` w każdym `urlId` oraz `url`, a także aktualizuje `domain` każdego komentarza. Obie wartości muszą być domenami, np. `old.example.com`.

Komentarze, strona, reakcje strony, głosy, powiadomienia i subskrypcje — wszystko jest przenoszone. Jeśli strona już istnieje pod adresem `to`, obie strony są scalane.

Migracja jest wykonywana jako zadanie wsadowe. Odpowiedź zawiera `batchJobId`. Odpytuj [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id), aby śledzić postęp. Po zakończeniu zadania zawiera ono wynik dla każdej migracji oraz `undoId`, który można przekazać do [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) w ciągu 90 dni.

Żądanie jest walidowane przed dodaniem czegokolwiek do kolejki. Jeśli którakolwiek migracja jest nieprawidłowa, całe żądanie kończy się błędem `422` i nic nie zostaje wykonane.

Dodanie migracji do kolejki nic nie kosztuje. Po zakończeniu zadania koszt wynosi `1` kredyt za każde `1000` przeniesionych komentarzy, z minimum `1`.

[inline-code-attrs-start title = 'Przykład cURL migracji stron'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania migracji stron'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Wykonywane w podanej kolejności. Maksymalnie 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Maksymalnie 1000 znaków. Białe znaki na początku i na końcu są usuwane. **/
    from: string
    /** Musi być różne od "from". Maksymalnie 1000 znaków. **/
    to: string
    /** "urlId" pasuje tylko do dokładnego urlId. "domain" wyszukuje i zamienia wartość w każdym urlId oraz url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi migracji stron'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Dołączane w przypadku błędu. Dla invalid-migration wskazuje indeks pierwszej nieprawidłowej migracji. **/
    reason?: string
    /** Przekaż do GET /api/v1/batch-jobs/:id, aby uzyskać postęp i wynik. **/
    batchJobId?: string
}
[inline-code-end]

#### Uwagi

- Zadania dla jednego tenanta wykonywane są pojedynczo, od najstarszych. Druga migracja czeka na zakończenie pierwszej.
- `PATCH /api/v1/pages/:id` z nowym `urlId` zmienia tylko stronę, a nie jej komentarze. Użyj tego endpointu, aby przenieść komentarze strony.