Queues a batch job that reverses every migration from one migrate-pages job, newest first. Available for 90 days.
Records changed since the migration are left alone, so a later edit is never overwritten.
Poll GET /api/v1/batch-jobs/{batchJobId} for the restored/skipped counts.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| undoId | string | Yes |  |

## Response

Returns: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Example

[inline-code-attrs-start title = 'undoPageMigrations Example'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t undoId = U("migration-undo-5f4d3c2b1a");

api->undoPageMigrations(tenantId, undoId)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Undo migration job queued") << std::endl;
        } else {
            std::wcout << U("Failed to queue undo job") << std::endl;
        }
    })
    .wait();
[inline-code-end]
