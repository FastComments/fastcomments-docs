[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API се користи за добављање коментара за приказ кориснику. На пример, он аутоматски филтрира
неодобрене коментаре и коментаре који су означени као спам.

Цена се заснива на броју враћених коментара и износи `1 кредит на сваких 30` враћених коментара, са минимумом од `1`.
Захтеви без `urlId`, `userId` или `hashTag` претражују цео ваш tenant и коштају `10x` више. На пример, добављање 150 коментара
кошта `5` кредита са `urlId`, а `50` кредита само са `fromDate`.

### Пагинација

Пагинација се може извршити на један од два начина, у зависности од захтева за перформансама и случаја употребе:

1. Најбрже: **Прерачуната пагинација (Precalculated Pagination)**:
   1. Тако ради FastComments када користите наше унапред направљене виџете и клијенте.
   2. Клик на „следећа" једноставно повећава број странице.
   3. Можете то замислити као добављање из key-value складишта.
   4. На овај начин, једноставно дефинишите параметар `page` почевши од `0` и смер сортирања као `direction`.
   5. Величине страница могу се прилагодити преко правила прилагођавања.
2. Најфлексибилније: **Флексибилна пагинација (Flexible Pagination)**:
   1. На овај начин можете дефинисати прилагођене параметре `limit` и `skip`. Не прослеђујте `page`.
   2. Подржан је и смер сортирања `direction`.
   3. `limit` је укупан број коментара за враћање након примене `skip`.
      - Пример: поставите `skip = 200, limit = 100` када је `page size = 100` и `page = 2`.
   4. Дечији коментари се и даље рачунају у пагинацију. То можете заобићи помоћу опције `asTree`.
      - Децу можете пагинирати преко `limitChildren` и `skipChildren`.
      - Дубину враћених низова можете ограничити преко `maxTreeDepth`.

### Низови (Threads)

1. Када користите `Precalculated Pagination`, коментари су груписани по *страници* и коментари у низовима утичу на укупну страницу.
   1. На овај начин, низови се могу одредити на клијенту на основу `parentId`.
   2. На пример, за страницу са једним коментаром највишег нивоа и 29 одговора, са постављеним `page=0` у API-ју - добићете само коментар највишег нивоа и ту 29 деце.
2. Када користите `Flexible Pagination`, можете дефинисати параметар `parentId`.
   1. Поставите ово на null да добијете само коментаре највишег нивоа.
   2. Затим да видите низове, позовите API поново и проследите `parentId`.
   3. Уобичајено решење је да се изврши API позив за коментаре највишег нивоа, а затим паралелни API позиви за добављање коментара за децу сваког коментара.
3. __НОВО од фебруара 2023!__ Добављање као стабло помоћу `&asTree=true`.
   1. Можете то замислити као `Flexible Pagination as a Tree`.
   2. У пагинацији се рачунају само коментари највишег нивоа.
   3. Поставите `parentId=null` да стабло почне од корена (морате поставити `parentId`).
   4. Поставите `skip` и `limit` за пагинацију.
   5. Поставите `asTree` на `true`.
   6. Цена у кредитима расте `2x`, јер наш backend мора да уради знатно више посла у овом сценарију.
   7. Поставите `maxTreeDepth`, `limitChildren` и `skipChildren` по жељи.

### Објашњење стабала

Када користите `asTree`, може бити тешко размотрити пагинацију. Ето корисне илустрације:

<div class="screenshot white-bg">
    <div class="title">Дијаграм пагинације стабла</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Дијаграм пагинације стабла" />
</div>

### Добављање коментара у контексту корисника

API `/comments` може се користити у два контекста, за различите случајеве употребе:

- За враћање коментара сортираних и означених информацијама за изградњу сопственог клијента.
  - У том случају, дефинишите query параметар `contextUserId`.
- За добављање коментара из вашег backend-а за прилагођене интеграције.
  - Платформа ће подразумевано користити ово без `contextUserId`.

[inline-code-attrs-start title = 'Коментари - прерачуната пагинација'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари - флексибилна пагинација'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари - флексибилна пагинација у контексту корисника'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари - флексибилна пагинација у контексту корисника, само коментари највишег нивоа'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Добављање коментара као стабла

Могуће је добити коментаре враћене као стабло, где пагинација рачуна само коментаре највишег нивоа.

[inline-code-attrs-start title = 'Коментари као стабло у контексту корисника'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Желите да добијете само коментаре највишег нивоа и непосредну децу? Ево једног начина:

[inline-code-attrs-start title = 'Коментари као стабло са максималном дубином'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Међутим, у вашем UI-ју можда треба да знате да ли треба приказати дугме „прикажи одговоре" на
сваком коментару. Када добављате коментаре као стабло, постоји својство `hasChildren` које се
додаје коментарима када је применљиво.

### Добављање коментара као стабла, претрага по hash тагу

Могуће је претраживати по hashtag-у помоћу API-ја, у целом вашем tenant-у (не ограничено на једну страницу или `urlId`).

У овом примеру изостављамо `urlId` и претражујемо по више hashtag-ова. API ће вратити само коментаре који имају све захтеване hashtag-ове.

[inline-code-attrs-start title = 'Коментари као стабло у контексту корисника, по hash тагу'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Сви параметри захтева

[inline-code-attrs-start title = 'Структура захтева за коментаре'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** The urlId (page url, or article id) the comments are associated with. **/
    urlId?: string
    /** Limit the comments returned by this user. **/
    userId?: string
    /** Use this to search by hashtag. To drill down to the intersection of multiple hashtags, do &hashTag=a&hashTag=b. **/
    hashTag?: string
    /** Only return comments with a date at or after this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    fromDate?: number
    /** Only return comments with a date at or before this time, in milliseconds since epoch. Without urlId, userId, or hashTag the credit cost is 10x. **/
    toDate?: number
    /** The sort direction. Default is MR (Most Relevant). Other options are OF (Oldest First) and NF (Newest First). **/
    direction?: 'MR' | 'OF' | 'NF'
    /** Precalculated Pagination: The page to fetch, starting with 0. Pass -1 for all comments (up to 250). **/
    page?: number
    /** Flexible Pagination: How many comments should we return? **/
    limit?: number
    /** Flexible Pagination: How many child comments should we return for each parent? **/
    limitChildren?: number
    /** Flexible Pagination: How many comments should we skip? **/
    skip?: number
    /** Flexible Pagination: How many child comments should we skip for each parent? **/
    skipChildren?: number
    /** For determining blocked and flagged comments. **/
    contextUserId?: string
    /** For determining blocked and flagged comments. **/
    anonUserId?: string
    /** For fetching child comments. **/
    parentId?: string
    /** For fetching as a tree. **/
    asTree?: boolean
    /** How far into the tree should we return data? 0 returns no children. 1 returns immediate children, etc. **/
    maxTreeDepth?: number
}
[inline-code-end]

### Одговор

[inline-code-attrs-start title = 'Структура одговора за коментаре'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** Included on failure. **/
    reason?: string
    /** The comments! **/
    comments: Comment[]
}
[inline-code-end]

### Корисни савети

#### URL ID

Вероватно желите да користите `Comment` API са параметром `urlId`. Можете прво позвати `Pages` API, да видите како изгледају вредности `urlId` доступне вам.

#### Анонимне радње

За анонимно коментарање вероватно желите да проследите `anonUserId` приликом добављања коментара, као и приликом пријављивања (flagging) и блокирања.

(!) Ово је обавезно за многе app store-ове, јер корисници морају моћи да пријаве садржај који су креирали други корисници и који виде, чак и ако нису пријављени. Неучињење тога може довести до уклањања ваше апликације са тог store-а.

#### Коментари се не враћају

Проверите да ли су ваши коментари одобрени и да нису спам.