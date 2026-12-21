[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten endpoint cofa każdą migrację z jednego zadania [`POST /api/v1/pages/migrations`](#pages-migrations-post). Wartość `undoId` uzyskasz z zakończonego zadania migracji za pomocą [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` może być używany przez 90 dni i tylko raz.

Cofnięcie działa jako zadanie wsadowe, tak samo jak migracja, a odpowiedź zawiera jego `batchJobId`. Po zakończeniu zadania jego `pageMigrationUndoResult` raportuje:

- `restored`: rekordy przywrócone do wartości sprzed migracji.
- `skipped`: rekordy pozostawione bez zmian, ponieważ zostały zmodyfikowane po migracji lub już nie istnieją. Późniejsza edycja nigdy nie jest nadpisywana.
- `notRestorable`: rekordy usunięte przez migrację podczas łączenia dwóch stron lub usuwania duplikatów reakcji strony. Tych nie można przywrócić.

Migracje są cofane od najnowszej, więc łańcuch taki jak `a` do `b`, a następnie `b` do `c`, jest rozwijany z powrotem do `a`. Zadanie migracji, które częściowo się nie powiodło, nadal można cofnąć, co odwraca zmiany wprowadzone przed niepowodzeniem.

Kolejkowanie cofnięcia nic nie kosztuje. Po zakończeniu zadania koszt wynosi `1` kredyt za każde `1000` przywróconych rekordów, z minimum `1`.

[inline-code-attrs-start title = 'Przykład cURL cofania migracji stron'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania cofania migracji stron'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi cofania migracji stron'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Dołączane w przypadku niepowodzenia.
     * undo-not-found (404): żadna migracja nie ma tego undoId lub jest starsze niż 90 dni.
     * already-undone (409) i undo-in-progress (409): migracja została cofnięta lub jej cofnięcie jest w kolejce lub w trakcie.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Dołączane w przypadku niepowodzenia. **/
    reason?: string
    /** Przekaż do GET /api/v1/batch-jobs/:id, aby uzyskać postęp i wynik. **/
    batchJobId?: string
}
[inline-code-end]