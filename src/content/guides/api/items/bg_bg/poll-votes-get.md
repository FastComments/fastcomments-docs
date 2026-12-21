[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Изброява отделните гласове зад броячите на една анкета, започвайки от най-старите. Един кредит на всеки 100 върнати гласа.

Анкетата принадлежи на коментар, така че гласовете се четат по една анкета наведнъж и `commentId` е задължителен. Можете допълнително да стесните
търсенето с `voterId`, за да проверите как е гласувал даден човек, или с `optionId`, за да изброите всички, които са избрали дадена опция.

На едно извикване се връщат най-много 1000 гласа. Използвайте `skip`, за да прелистите още.

Настройката `privacy` на анкетата се зачита: гласовете на анонимна анкета не могат да бъдат прочетени и заявката се проваля
с `poll-anonymous`. Вижте структурата на `PollVote` за подробности.

[inline-code-attrs-start title = 'Пример за PollVotes Get с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура на отговора PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Броене на гласовете по опция

Не е нужно да събирате тези числа, за да получите резултатите - анкетата носи собствени броячи. Прочетете анкетата с
`GET /api/v1/polls/:commentId` вместо това и използвайте този API, когато трябва да знаете кой е гласувал.

### Всяка анкета на страница

Няма списък на гласовете за цялата страница. За да направите отчет за цяла страница, извлечете нейните коментари с
`GET /api/v1/comments`, което връща анкетата на всеки коментар и нейните броячи, а след това прочетете гласовете за
анкетите, които ви интересуват.