[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Голоси потрібно отримувати за `urlId`.

Вартість залежить від кількості повернутих голосів — `1 кредит за 1000` голосів, з мінімумом `1`.

### Типи голосів

Існує три типи голосів:

- Автентифіковані голоси, які застосовуються до відповідного коментаря. Ви можете створювати їх через цей API.
- Автентифіковані голоси, які **очікують** перевірки і тому ще не застосовані до коментаря. Вони створюються, коли користувач використовує механізм *login to vote* на FastComments.com.
- Анонімні голоси, які застосовуються до відповідного коментаря. Вони створюються разом з анонімним коментуванням.

Вони повертаються в окремих списках в API, щоб зменшити плутанину.

[inline-code-attrs-start title = 'Приклад запиту голосів через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту голосів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді голосів'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Включається у разі помилки. **/
    reason?: string
    /** Авторизовані, перевірені голоси, застосовані до відповідних коментарів. **/
    appliedAuthorizedVotes: Vote[]
    /** Анонімні голоси, застосовані до відповідних коментарів. **/
    appliedAnonymousVotes: Vote[]
    /** Голоси, що очікують перевірки, ще не застосовані до відповідних коментарів. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Примітки щодо анонімних голосів

Зверніть увагу, що анонімні голоси, створені через цей API, з’являться в списку `appliedAuthorizedVotes`. Вони вважаються авторизованими, оскільки були створені через API з API-ключем.

Структура `appliedAnonymousVotes` призначена для голосів, створених без email, API-ключа тощо.