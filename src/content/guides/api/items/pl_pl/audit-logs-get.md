[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

To API korzysta ze stronicowania, zapewnianego przez parametry `skip`, `limit`, `before` i `after`. AuditLogs są zwracane w stronach po `1000` domyślnie, z maksymalnym `limit` równym `10000`, posortowane według `when` i `id`. Strony są duże, ponieważ ten punkt końcowy jest zwykle używany do eksportu historii, a nie do interaktywnego przeglądania jej strona po stronie.

Każde `100` zwróconych logów ma koszt `1` kredytu.

Domyślnie otrzymasz listę z **najnowszymi elementami na początku**. Dzięki temu możesz odpytywać zaczynając od `skip=0`, stronicując aż do znalezienia ostatniego rekordu, który już przetworzyłeś.

Alternatywnie możesz sortować od najstarszych i stronicować, aż nie będzie więcej rekordów.

Sortowanie można wykonać ustawiając `order` na `ASC` lub `DESC`. Domyślną wartością jest `DESC`.

Odpytywanie według daty jest możliwe za pomocą `before` i `after` jako znaczników czasu z milisekundami. `before` i `after` NIE są inkluzywne, a każdy z nich może być użyty osobno.

## Ustalenie, co wydarzyło się z daną osobą

Każde zdarzenie rejestruje, kto je wykonał (`username`, `userId`, `ip`) oraz, osobno, na czym zostało wykonane. `targetLabel` to czytelna dla człowieka etykieta tego obiektu, na przykład `jsmith (jsmith@example.com)`, a `targetId` to jego identyfikator. Użyj `target` do dopasowania podciągu bez rozróżniania wielkości liter w etykiecie, gdy znasz imię i nazwisko lub e-mail osoby, ale nie jej identyfikator.

Usunięcia przechwytują etykietę w momencie zdarzenia, więc usunięty użytkownik lub moderator może być nadal zidentyfikowany po zniknięciu bazowego rekordu.

## Zarządzane dzierżawy

Jeśli Twoja dzierżawa zarządza innymi dzierżawami, ustaw `includeManagedTenants=true`, aby zwrócić zdarzenia ze swojej dzierżawy i każdej zarządzanej przez nią dzierżawy w jednej odpowiedzi. Pole `tenantId` każdego zwróconego loga mówi Ci, z której dzierżawy pochodzi.

[inline-code-attrs-start title = 'Przykład cURL dla AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Maksymalnie 10000. Domyślnie 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Tylko zdarzenia wykonane przez tego użytkownika. **/
    username?: string
    /** Tylko zdarzenia z tego adresu IP. **/
    ip?: string
    /** Tylko zdarzenia tego typu. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Tylko zdarzenia dla tego zasobu, np. User lub Moderator. **/
    resourceName?: string
    /** Tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. **/
    targetId?: string
    /** Dopasowanie podciągu bez rozróżniania wielkości liter w etykiecie dotkniętego obiektu. **/
    target?: string
    /** Zwróć także zdarzenia z dzierżaw zarządzanych przez tę dzierżawę. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    /** Logi! **/
    auditLogs: AuditLog[]
}
[inline-code-end]