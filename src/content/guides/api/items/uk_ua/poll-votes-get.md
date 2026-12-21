[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Показує окремі голоси, з яких складаються результати одного опитування, від найстаріших до найновіших. Один кредит за кожні 100 повернених голосів.

Опитування належить до коментаря, тому голоси зчитуються по одному опитуванню за раз, і `commentId` є обов'язковим. Можна звузити вибірку
за допомогою `voterId`, щоб перевірити, як проголосувала конкретна особа, або за допомогою `optionId`, щоб отримати список усіх, хто обрав певний варіант.

За один запит повертається щонайбільше 1000 голосів. Використовуйте `skip` для посторінкового перегляду.

Налаштування `privacy` опитування враховується: голоси анонімного опитування прочитати не можна, і запит завершується помилкою
з кодом `poll-anonymous`. Дивіться структуру `PollVote` для деталей.

[inline-code-attrs-start title = 'Приклад cURL-запиту PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Підрахунок голосів за варіантами

Вам не потрібно підсумовувати ці значення, щоб отримати результати — опитування вже містить власні лічильники. Прочитайте опитування за допомогою
`GET /api/v1/polls/:commentId`, і використовуйте цей API, коли потрібно дізнатися, хто саме голосував.

### Усі опитування на сторінці

Не існує списку голосів для всієї сторінки. Що звітувати по цілій сторінці, отримайте її коментарі за допомогою
`GET /api/v1/comments`, який повертає опитування кожного коментаря та його лічильники, а потім зчитайте голоси для
потрібних вам опитувань.