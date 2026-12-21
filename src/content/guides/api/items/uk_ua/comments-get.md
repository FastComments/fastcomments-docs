[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API використовується для отримання коментарів для відображення користувачеві. Наприклад, він автоматично відфільтровує
неопубліковані або спам-коментарі.

Вартість залежить від кількості повернутих коментарів — `1 кредит за 30` коментарів, мінімум `1`.
Запити без `urlId`, `userId` або `hashTag` здійснюють пошук по всьому вашому тенанті і коштують у `10x` дорожче. Наприклад, отримання 150 коментарів
коштує `5` кредитів з `urlId` і `50` кредитів лише з `fromDate`.

### Пагінація

Пагінацію можна виконати одним із двох способів, залежно від вимог до продуктивності та сценарію використання:

1. Найшвидший: **Попередньо розрахована пагінація**:
   1. Саме так працює FastComments, коли ви використовуєте наші готові віджети та клієнти.
   2. Натискання «далі» просто збільшує кількість сторінки.
   3. Можна уявити це як отримання даних із сховища ключ-значення.
   4. У такому разі просто визначте параметр `page`, починаючи з `0`, і напрямок сортування як `direction`.
   5. Розміри сторінок можна налаштувати за допомогою правил кастомізації.
2. Найгнучкіший: **Гнучка пагінація**:
   1. У такому разі ви можете визначити власні параметри `limit` і `skip`. Не передавайте `page`.
   2. Також підтримується напрямок сортування `direction`.
   3. `limit` — це загальна кількість для повернення після застосування `skip`.
      - Приклад: встановіть `skip = 200, limit = 100`, коли `page size = 100` і `page = 2`.
   4. Дочірні коментарі все одно враховуються в пагінації. Обійти це можна за допомогою опції `asTree`.
      - Ви можете здійснювати пагінацію дочірніх коментарів через `limitChildren` і `skipChildren`.
      - Ви можете обмежити глибину повернутих гілок через `maxTreeDepth`.

### Гілки (Threads)

1. При використанні `Попередньо розрахованої пагінації` коментарі групуються за *сторінками*, і коментарі в гілках впливають на загальну сторінку.
   1. Таким чином, гілки можуть визначатися на клієнті на основі `parentId`.
   2. Наприклад, для сторінки з одним коментарем верхнього рівня та 29 відповідями при встановленні `page=0` в API — ви отримаєте лише коментар верхнього рівня та 29 дочірніх коментарів.
2. При використанні `Гнучкої пагінації` ви можете визначити параметр `parentId`.
   1. Встановіть його як null, щоб отримати лише коментарі верхнього рівня.
   2. Потім для перегляду гілок знову викличте API і передайте `parentId`.
   3. Поширеним рішенням є виклик API для коментарів верхнього рівня, а потім паралельні виклики API для отримання коментарів дочірніх елементів кожного коментаря.
3. __НОВЕ з лютого 2023!__ Отримання у вигляді дерева за допомогою `&asTree=true`.
   1. Можна уявити це як `Гнучку пагінацію у вигляді дерева`.
   2. У пагінації враховуються лише коментарі верхнього рівня.
   3. Встановіть `parentId=null`, щоб почати дерево з кореня (ви повинні встановити `parentId`).
   4. Встановіть `skip` і `limit` для пагінації.
   5. Встановіть `asTree` у `true`.
   6. Вартість у кредитах зростає у `2x`, оскільки нашому бекенду доводиться виконувати значно більше роботи в цьому сценарії.
   7. Встановіть `maxTreeDepth`, `limitChildren` і `skipChildren` за потреби.

### Пояснення дерев

При використанні `asTree` може бути складно міркувати про пагінацію. Ось наочна ілюстрація:

<div class="screenshot white-bg">
    <div class="title">Діаграма пагінації у вигляді дерева</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Діаграма пагінації у вигляді дерева" />
</div>

### Отримання коментарів у контексті користувача

API `/comments` можна використовувати у двох контекстах для різних сценаріїв використання:

- Для повернення коментарів, відсортованих і позначених інформацією для створення власного клієнта.
  - У цьому випадку визначте параметр запиту `contextUserId`.
- Для отримання коментарів із вашого бекенду для кастомних інтеграцій.
  - Платформа за замовчуванням використовує цей режим без `contextUserId`.

[inline-code-attrs-start title = 'Попередньо розрахована пагінація коментарів'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Гнучка пагінація коментарів'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Гнучка пагінація коментарів у контексті користувача'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Гнучка пагінація коментарів у контексті користувача лише для коментарів верхнього рівня'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Отримання коментарів у вигляді дерева

Можна отримати коментарі у вигляді дерева, де пагінація враховує лише коментарі верхнього рівня.

[inline-code-attrs-start title = 'Коментарі у вигляді дерева в контексті користувача'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Хочете отримати лише коментарі верхнього рівня та безпосередні дочірні коментарі? Ось один зі способів:

[inline-code-attrs-start title = 'Коментарі у вигляді дерева з максимальною глибиною'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Однак у вашому інтерфейсі може знадобитися знати, чи показувати кнопку «показати відповіді» на
кожному коментарі. При отриманні коментарів у вигляді дерева є властивість `hasChildren`, яка додається
до коментарів, коли це застосовно.

### Отримання коментарів у вигляді дерева з пошуком за хештегом

Можна здійснювати пошук за хештегом за допомогою API по всьому вашому тенанту (не обмежуючись однією сторінкою або `urlId`).

У цьому прикладі ми опускаємо `urlId` і здійснюємо пошук за кількома хештегами. API поверне лише ті коментарі, які містять усі запитані хештеги.

[inline-code-attrs-start title = 'Коментарі у вигляді дерева в контексті користувача за хештегом'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Усі параметри запиту

[inline-code-attrs-start title = 'Структура запиту коментарів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Відповідь

[inline-code-attrs-start title = 'Структура відповіді коментарів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Корисні поради

#### URL ID

Ймовірно, ви захочете використовувати API `Comment` з параметром `urlId`. Ви можете спочатку викликати API `Pages`, щоб побачити, як виглядають доступні вам значення `urlId`.

#### Анонімні дії

Для анонімного коментування, ймовірно, варто передавати `anonUserId` при отриманні коментарів, а також при скаргах та блокуванні.

(!) Це потрібно для багатьох магазинів застосунків, оскільки користувачі повинні мати можливість поскаржитися на створений користувачами контент, який вони бачать, навіть якщо вони не увійшли в систему. Невиконання цієї вимоги може призвести до видалення вашого застосунку з відповідного магазину.

#### Коментарі не повертаються

Перевірте, чи ваші коментарі схвалені та не є спамом.