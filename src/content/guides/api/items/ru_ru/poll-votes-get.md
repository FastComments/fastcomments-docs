[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Выводит отдельные голоса, стоящие за счётами одного опроса, начиная с самых старых. Один кредит за каждые 100 возвращённых голосов.

Опрос принадлежит комментарию, поэтому голоса читаются по одному опросу за раз, и `commentId` является обязательным. Можно дополнительно сузить выбор: с помощью `voterId` — чтобы узнать, как проголосовал конкретный человек, или с помощью `optionId` — чтобы получить список всех, кто выбрал данный вариант.

За один вызов возвращается не более 1000 голосов. Используйте `skip` для постраничного просмотра большего количества.

Настройка `privacy` опроса соблюдается: голоса анонимного опроса прочитать нельзя, и запрос завершится ошибкой `poll-anonymous`. Подробности см. в структуре `PollVote`.

[inline-code-attrs-start title = 'Пример cURL-запроса PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура ответа PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Подсчёт голосов по вариантам

Вам не нужно суммировать эти данные, чтобы получить результаты — опрос содержит собственные счётчики. Вместо этого прочитайте опрос с помощью `GET /api/v1/polls/:commentId` и используйте этот API, когда нужно узнать, кто голосовал.

### Все опросы на странице

Общего списка голосов по всей странице нет. Чтобы получить отчёт по всей странице, получите её комментарии с помощью `GET /api/v1/comments`, который возвращает опрос каждого комментария и его счётчики, а затем прочитайте голоса для интересующих вас опросов.