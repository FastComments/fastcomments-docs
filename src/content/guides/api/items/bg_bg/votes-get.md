[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Гласовете трябва да се извличат по `urlId`.

Цената се базира на броя върнати гласове — `1 кредит на 1000` върнати гласа, с минимум `1`.

### Видове гласове

Има три вида гласове:

- Автентикирани гласове, които се прилагат към съответния коментар. Можете да ги създавате чрез този API.
- Автентикирани гласове, които са **в очакване** на проверка и затова все още не са приложени към коментара. Те се създават, когато потребител използва механизма *login to vote* на FastComments.com.
- Анонимни гласове, които се прилагат към съответния коментар. Те се създават заедно с анонимното коментиране.

Те се връщат в отделни списъци в API, за да се намали объркването.

[inline-code-attrs-start title = 'Пример за гласове с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за гласове'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за гласове'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Включва се при неуспех. **/
    reason?: string
    /** Авторизирани, проверени гласове, приложени към съответните им коментари. **/
    appliedAuthorizedVotes: Vote[]
    /** Анонимни гласове, приложени към съответните им коментари. **/
    appliedAnonymousVotes: Vote[]
    /** Гласове в очакване на проверка, все още не приложени към съответните им коментари. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Бележки за анонимните гласове

Имайте предвид, че анонимните гласове, създадени чрез този API, ще се появят в списъка `appliedAuthorizedVotes`. Те се считат за авторизирани, тъй като са създадени чрез API с API ключ.

Структурата `appliedAnonymousVotes` е за гласове, създадени без имейл, API ключ и т.н.