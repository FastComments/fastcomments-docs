[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ова рута премешта коментаре и странице са једног `urlId` или домена на други, исто као [алат за миграцију домена](/guide-migrations.html#migrating-domains) у контролном панелу. У једном захтеву може се послати до 100 миграција. Извршавају се датим редоследом, тако да `a` у `b` па затим `b` у `c` ради.

Свака миграција има `type`:

- `urlId` премешта страницу чији је `urlId` тачно `from`. `post-1` се не поклапа са `post-10`.
- `domain` тражи и замењује `from` у сваком `urlId` и `url`, и ажурира `domain` сваког коментара. Обе вредности морају бити домен, као `old.example.com`.

Коментари, страница, реакције странице, гласови, обавештења и претплате се сви премештају. Ако страница већ постоји на `to`, две странице се спајају.

Миграција се извршава као batch посао. Одговор садржи `batchJobId`. Питајте [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) да бисте пратили његов напредак. Када се посао заврши, има резултат за сваку миграцију и `undoId` који можете проследити на [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) у року од 90 дана.

Захтев се валидира пре него што се било шта стави у ред. Ако је било која миграција неважећа, цео захтев пада са `422` и ништа се не извршава.

Стављање миграције у ред не кошта ништа. Када се посао заврши, кошта `1` кредит на сваких `1000` премештених коментара, са минимумом од `1`.

[inline-code-attrs-start title = 'Пример cURL захтева за миграције страница'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура захтева за миграције страница'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Извршавају се датим редоследом. Највише 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Највише 1000 карактера. Водећи и завршни размаци се уклањају. **/
    from: string
    /** Мора бити различито од "from". Највише 1000 карактера. **/
    to: string
    /** "urlId" поклапа само тачан urlId. "domain" тражи и замењује вредност у сваком urlId и url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за миграције страница'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Укључено у случају неуспеха. За invalid-migration, ово наводи индекс прве неважеће миграције. **/
    reason?: string
    /** Проследите на GET /api/v1/batch-jobs/:id за напредак и резултат. **/
    batchJobId?: string
}
[inline-code-end]

#### Напомене

- Послови за један станар (tenant) извршавају се један по један, најстарији прво. Друга миграција чека да се прва заврши.
- `PATCH /api/v1/pages/:id` са новим `urlId` мења само страницу, а не њене коментаре. Користите ову руту да преместите коментаре странице.