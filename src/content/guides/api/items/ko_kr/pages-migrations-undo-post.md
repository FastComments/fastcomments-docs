[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 라우트는 하나의 [`POST /api/v1/pages/migrations`](#pages-migrations-post) 작업에서 수행된 모든 마이그레이션을 되돌립니다. `undoId`는 완료된 마이그레이션 작업에서 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id)를 통해 얻을 수 있습니다. `undoId`는 90일 동안 유효하며 한 번만 사용할 수 있습니다.

되돌리기 작업은 마이그레이션과 마찬가지로 배치 작업으로 실행되며, 응답에는 해당 `batchJobId`가 포함됩니다. 작업이 완료되면 `pageMigrationUndoResult`에 다음이 보고됩니다:

- `restored`: 마이그레이션 이전 값으로 복원된 레코드.
- `skipped`: 마이그레이션 이후 변경되었거나 더 이상 존재하지 않아 그대로 유지된 레코드. 이후의 수정 사항은 절대 덮어쓰지 않습니다.
- `notRestorable`: 두 페이지를 병합하거나 중복 페이지 반응을 제거하는 과정에서 마이그레이션이 삭제한 레코드. 이러한 레코드는 복구할 수 없습니다.

마이그레이션은 가장 최근 것부터 역순으로 되돌려지므로, `a`에서 `b`로 이어지고 `b`에서 `c`로 이어지는 체인은 다시 `a`로 되돌아갑니다. 중간에 실패한 마이그레이션 작업도 되돌릴 수 있으며, 이 경우 실패 전에 수행한 변경 사항이 되돌려집니다.

되돌리기를 대기열에 넣는 것은 비용이 들지 않습니다. 작업이 완료되면 복원된 레코드 `1000`개당 `1` 크레딧이 청구되며, 최소 `1` 크레딧입니다.

[inline-code-attrs-start title = '페이지 마이그레이션 되돌리기 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = '페이지 마이그레이션 되돌리기 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = '페이지 마이그레이션 되돌리기 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Included on failure.
     * undo-not-found (404): no migration has this undoId, or it is older than 90 days.
     * already-undone (409) and undo-in-progress (409): the migration has been undone, or an undo of it is queued or running.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Included on failure. **/
    reason?: string
    /** Pass to GET /api/v1/batch-jobs/:id for progress and the result. **/
    batchJobId?: string
}
[inline-code-end]