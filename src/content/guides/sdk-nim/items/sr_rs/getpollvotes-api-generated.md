Појединачни гласови иза укупних резултата једне анкете, од најстаријих ка најновијим.

Анкета припада коментару, тако да се гласови увек читају једна анкета истовремено - commentId је обавезан. Тиме
сваки упит остаје на индексима које колекција већ има.

Поштује приватност анкете: гласови анонимне анкете се не могу читати (poll-anonymous), ни овде ни преко id-ја.

## Параметри

| Назив | Тип | Обавезан | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| options | GetPollVotesOptions | Не |  |

## Одговор

Враћа: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Пример

[inline-code-attrs-start title = 'getPollVotes пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVotes(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotesOptions()
)

if response.isSome:
  let pollVotes = response.get()
  echo "Found ", pollVotes.votes.len, " votes"
else:
  echo "Failed to fetch poll votes: ", httpResponse.status
[inline-code-end]