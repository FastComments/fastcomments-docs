[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Наводи појединачне гласове који стоје иза бројача једне анкете, почев од најстаријих. Један кредит на сваких 100 враћених гласова.

Анкета припада коментару, па се гласови читају једну анкету истовремено и `commentId` је обавезан. Даље можете сузити
помоћу `voterId` да проверите како је гласала једна особа, или помоћу `optionId` да наведете све који су изабрали дату опцију.

Највише 1000 гласова се враћа по позиву. Користите `skip` за листање кроз више.

Поштује се подешавање `privacy` анкете: гласови на анонимној анкети се не могу читати, а захтев неуспева
са грешком `poll-anonymous`. Погледајте структуру `PollVote` за детаље.

[inline-code-attrs-start title = 'Пример cURL захтева за PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура одговора PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Бројање гласова по опцији

Не морате сами да сабирате ове вредности да бисте добили резултате — анкета носи сопствене бројаче. Прочитајте анкету помоћу
`GET /api/v1/polls/:commentId` уместо тога, и користите овај API када треба да знате ко је гласао.

### Све анкете на страници

Не постоји листање гласова за целу страницу. Да бисте извештавали о целој страници, преузмите њене коментаре помоћу
`GET /api/v1/comments`, који враћа анкету сваког коментара и њене бројаче, а затим прочитајте гласове за
анкете које вас занимају.