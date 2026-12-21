[api-resource-header-start name = 'Sayfa Geçişleri'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu rota, tek bir [`POST /api/v1/pages/migrations`](#pages-migrations-post) işinden yapılan tüm geçişleri geri alır. `undoId` değerini, tamamlanmış geçiş işinden [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) ile alın. Bir `undoId` 90 gün boyunca ve yalnızca bir kez kullanılabilir.

Geri alma, geçişin kendisi gibi bir toplu iş (batch job) olarak çalışır ve yanıt, `batchJobId` değerini içerir. İş tamamlandığında, `pageMigrationUndoResult` şunları bildirir:

- `restored`: geçişten önceki değerlerine geri getirilen kayıtlar.
- `skipped`: geçişten sonra değiştikleri için veya artık mevcut olmadıkları için dokunulmayan kayıtlar. Sonraki bir düzenleme asla üzerine yazılmaz.
- `notRestorable`: geçiş sırasında iki sayfa birleştirilirken veya yinelenen sayfa tepkileri kaldırılırken silinen kayıtlar. Bunlar geri getirilemez.

Geçişler en yeniden en eskiye doğru geri alınır, yani `a`'dan `b`'ye ve ardından `b`'den `c`'ye giden bir zincir `a`'ya kadar geri sarılır. Yarıda başarısız olmuş bir geçiş işi de geri alınabilir; bu, başarısız olmadan önce yaptığı değişiklikleri geri alır.

Bir geri alma işini kuyruğa almak ücretsizdir. İş tamamlandığında, geri getirilen her `1000` kayıt için `1` kredi ücret alınır; minimum `1`'dir.

[inline-code-attrs-start title = 'Sayfa Geçişlerini Geri Alma cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Sayfa Geçişlerini Geri Alma İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Sayfa Geçişlerini Geri Alma Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Başarısızlık durumunda dahil edilir.
     * undo-not-found (404): bu undoId'ye sahip bir geçiş yok veya 90 günden daha eski.
     * already-undone (409) ve undo-in-progress (409): geçiş geri alınmış veya geri alma işlemi kuyrukta ya da çalışıyor.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    /** İlerleme ve sonuç için GET /api/v1/batch-jobs/:id adresine iletin. **/
    batchJobId?: string
}
[inline-code-end]