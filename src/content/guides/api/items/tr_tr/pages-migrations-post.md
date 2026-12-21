[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu rota, yorumları ve sayfaları bir `urlId` veya domain'den diğerine taşır; paneldeki [Domain Migration aracı](/guide-migrations.html#migrating-domains) ile aynı şekilde. İstek başına en fazla 100 migration gönderilebilir. Bunlar verilen sırayla çalışır, yani önce `a`'dan `b`'ye, ardından `b`'den `c`'ye olan bir migration çalışır.

Her migration'ın bir `type`'ı vardır:

- `urlId`, `urlId` değeri tam olarak `from` olan sayfayı taşır. `post-1`, `post-10` ile eşleşmez.
- `domain`, her `urlId` ve `url` içinde `from` değerini bulup değiştirir ve her yorumun `domain`'ini günceller. Her iki değer de `old.example.com` gibi bir domain olmalıdır.

Yorumlar, sayfa, sayfa tepkileri, oylar, bildirimler ve aboneliklerin tümü taşınır. `to` konumunda zaten bir sayfa varsa, iki sayfa birleştirilir.

Migration, bir toplu iş (batch job) olarak çalışır. Yanıt bir `batchJobId` içerir. İlerlemesini takip etmek için [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) uç noktasını yoklayın. İş tamamlandığında her migration için bir sonuç ve 90 gün içinde [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) ucuna iletebileceğiniz bir `undoId` bulunur.

İstek, herhangi bir şey kuyruğa alınmadan önce doğrulanır. Herhangi bir migration geçersizse, tüm istek `422` hatasıyla başarısız olur ve hiçbir şey çalışmaz.

Bir migration'ı kuyruğa almak ücretsizdir. İş bittiğinde, taşınan her `1000` yorum için `1` kredi maliyeti oluşur; minimum `1`'dir.

[inline-code-attrs-start title = 'Page Migrations cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Page Migrations İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Verilen sırayla çalışır. En fazla 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** En fazla 1000 karakter. Baştaki ve sondaki boşluklar kaldırılır. **/
    from: string
    /** "from" değerinden farklı olmalıdır. En fazla 1000 karakter. **/
    to: string
    /** "urlId" yalnızca tam urlId ile eşleşir. "domain" her urlId ve url içindeki değeri bulup değiştirir. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Page Migrations Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Başarısızlık durumunda dahil edilir. invalid-migration durumunda, ilk geçersiz migration'ın indeksini belirtir. **/
    reason?: string
    /** İlerleme ve sonuç için GET /api/v1/batch-jobs/:id ucuna iletin. **/
    batchJobId?: string
}
[inline-code-end]

#### Notlar

- Tek bir tenant için işler aynı anda birer birer, eskiden yeniye doğru çalışır. İkinci migration, ilk işin bitmesini bekler.
- Yeni bir `urlId` ile `PATCH /api/v1/pages/:id` yalnızca sayfayı değiştirir, yorumlarını değil. Bir sayfanın yorumlarını taşımak için bu rotayı kullanın.