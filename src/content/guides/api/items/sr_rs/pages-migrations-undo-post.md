[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ова рута поништава сваку миграцију из једног посла [`POST /api/v1/pages/migrations`](#pages-migrations-post). `undoId` преузмите из завршеног посла миграције преко [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` може да се користи 90 дана и само једном.

Поништавање се извршава као batch посао, исто као и миграција, а одговор садржи његов `batchJobId`. Када се посао заврши, његов `pageMigrationUndoResult` извештава:

- `restored`: записи враћени на вредности из времена пре миграције.
- `skipped`: записи који су остављени нетакнути јер су измењени након миграције или више не постоје. Каснија измена се никада не преписује.
- `notRestorable`: записи које је миграција обрисала приликом спајања две странице или уклањања дупликат page reacts. Ови се не могу вратити.

Миграције се поништавају од најновије ка старијој, тако да се ланац попут `a` у `b`, па `b` у `c`, одмотава назад до `a`. Посао миграције који је пропао на пола пута такође може бити поништен, чиме се поништавају измене које је направио пре него што је пропао.

Заказивање поништавања ништа не кошта. Када се посао заврши, кошта `1` кредит по `1000` враћених записа, са минимумом од `1`.

[inline-code-attrs-start title = 'Пример cURL захтева за поништавање миграција страница'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за поништавање миграција страница'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за поништавање миграција страница'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Укључено у случају неуспеха.
     * undo-not-found (404): ниједна миграција нема овај undoId, или је старији од 90 дана.
     * already-undone (409) и undo-in-progress (409): миграција је већ поништена, или је њено поништавање заказано или у току.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Укључено у случају неуспеха. **/
    reason?: string
    /** Проследите на GET /api/v1/batch-jobs/:id за напредак и резултат. **/
    batchJobId?: string
}
[inline-code-end]