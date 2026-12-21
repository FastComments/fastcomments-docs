[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API се използва за извличане на коментари за показване на потребител. Например той автоматично филтрира
неодобрените и спам коментарите.

Цената се базира на броя върнати коментари — `1 кредит на 30` върнати коментара, с минимум `1`.
Заявки без `urlId`, `userId` или `hashTag` претърсват целия ви tenant и струват `10x` повече. Например извличането на 150 коментара
струва `5` кредита с `urlId`, и `50` кредита само с `fromDate`.

### Пагинация

Пагинацията може да се извърши по един от два начина, в зависимост от изискванията за производителност и случая на употреба:

1. Най-бърз: **Предварително изчислена пагинация (Precalculated Pagination)**:
   1. Така работи FastComments, когато използвате нашите готови уиджети и клиенти.
   2. Натискането на „следваща“ просто увеличава броя на страницата.
   3. Можете да си представите това като извличане от key-value хранилище.
   4. По този начин просто дефинирате параметър `page`, започвайки от `0`, и посока на сортиране като `direction`.
   5. Размерът на страницата може да се персонализира чрез правила за персонализация.
2. Най-гъвкав: **Гъвкава пагинация (Flexible Pagination)**:
   1. По този начин можете да дефинирате персонализирани параметри `limit` и `skip`. Не подавайте `page`.
   2. Поддържа се и посоката на сортиране `direction`.
   3. `limit` е общият брой за връщане след прилагане на `skip`.
      - Пример: задайте `skip = 200, limit = 100`, когато `page size = 100` и `page = 2`.
   4. Дъщерните коментари също се броят в пагинацията. Можете да заобиколите това чрез опцията `asTree`.
      - Можете да пагинирате дъщерните коментари чрез `limitChildren` и `skipChildren`.
      - Можете да ограничите дълбочината на върнатите нишки чрез `maxTreeDepth`.

### Нишки (Threads)

1. Когато използвате `Precalculated Pagination`, коментарите се групират по *страница* и коментарите в нишките влияят на цялата страница.
   1. По този начин нишките могат да се определят на клиента въз основа на `parentId`.
   2. Например, при страница с един коментар от най-високо ниво и 29 отговора, и задаване на `page=0` в API-то — ще получите само коментара от най-високо ниво и 29-те деца.
2. Когато използвате `Flexible Pagination`, можете да дефинирате параметър `parentId`.
   1. Задайте го на null, за да получите само коментарите от най-високо ниво.
   2. След това, за да прегледате нишките, извикайте API-то отново и подайте `parentId`.
   3. Често срещано решение е да направите API извикване за коментарите от най-високо ниво и след това паралелни API извиквания за коментарите на децата на всеки коментар.
3. __НОВО От февруари 2023!__ Извличане като дърво чрез `&asTree=true`.
   1. Можете да си представите това като `Flexible Pagination as a Tree`.
   2. Само коментарите от най-високо ниво се броят в пагинацията.
   3. Задайте `parentId=null`, за да започне дървото от корена (трябва да зададете `parentId`).
   4. Задайте `skip` и `limit` за пагинация.
   5. Задайте `asTree` на `true`.
   6. Цената в кредити се увеличава `2x`, тъй като нашият backend трябва да извърши значително повече работа в този сценарий.
   7. Задайте `maxTreeDepth`, `limitChildren` и `skipChildren` по желание.

### Обяснение на дърветата

Когато използвате `asTree`, може да е трудно да се разсъждава за пагинацията. Ето полезна илюстрация:

<div class="screenshot white-bg">
    <div class="title">Диаграма на пагинацията като дърво</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Диаграма на пагинацията като дърво" />
</div>

### Извличане на коментари в контекста на потребител

API-то `/comments` може да се използва в два контекста, за различни случаи на употреба:

- За връщане на коментари, сортирани и маркирани с информация за изграждане на собствен клиент.
  - В този случай дефинирайте query параметър `contextUserId`.
- За извличане на коментари от вашия backend за персонализирани интеграции.
  - Платформата ще използва това по подразбиране без `contextUserId`.

[inline-code-attrs-start title = 'Коментари с предварително изчислена пагинация'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари с гъвкава пагинация'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари с гъвкава пагинация в потребителски контекст'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Коментари с гъвкава пагинация в потребителски контекст, само коментари от най-високо ниво'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Получаване на коментарите като дърво

Възможно е да получите коментарите като дърво, като пагинацията брои само коментарите от най-високо ниво.

[inline-code-attrs-start title = 'Коментари като дърво в потребителски контекст'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Искате да получите само коментарите от най-високо ниво и непосредствените им деца? Ето един начин:

[inline-code-attrs-start title = 'Коментари като дърво с максимална дълбочина'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Въпреки това, в потребителския си интерфейс може да се наложи да знаете дали да покажете бутон „покажи отговори“ на
всеки коментар. При извличане на коментари като дърво съществува свойство `hasChildren`, което се добавя
към коментарите, когато е приложимо.

### Получаване на коментарите като дърво, търсене по хештаг

Възможно е да търсите по хештаг чрез API-то, в целия ви tenant (не е ограничено до една страница или `urlId`).

В този пример пропускаме `urlId` и търсим по няколко хештага. API-то ще върне само коментарите, които имат всички заявенi хештагове.

[inline-code-attrs-start title = 'Коментари като дърво в потребителски контекст, по хештаг'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Всички параметри на заявката

[inline-code-attrs-start title = 'Структура на заявката за коментари'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Отговорът

[inline-code-attrs-start title = 'Структура на отговора за коментари'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Полезни съвети

#### URL ID

Вероятно искате да използвате API-то `Comment` с параметъра `urlId`. Можете първо да извикате API-то `Pages`, за да видите как изглеждат наличните за вас стойности на `urlId`.

#### Анонимни действия

За анонимно коментиране вероятно искате да подавате `anonUserId` при извличане на коментари, както и при маркиране и блокиране.

(!) Това е изисквано от много магазини за приложения, тъй като потребителите трябва да могат да маркират съдържание, създадено от потребители, което виждат, дори да не са влезли. Неспазването може да доведе до премахване на приложението ви от съответния магазин.

#### Коментарите не се връщат

Проверете дали коментарите ви са одобрени и не са спам.