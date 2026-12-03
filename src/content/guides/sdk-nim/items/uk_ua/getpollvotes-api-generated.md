Окремі голоси, що формують підсумки одного опитування, від найстаріших до найновіших.

Опитування належить до коментаря, тому голоси завжди зчитуються по одному опитуванню за раз — commentId є обов'язковим. Це
дозволяє кожному запиту використовувати індекси, які вже є в колекції.

Дотримується політики приватності опитування: голоси анонімного опитування не можна прочитати (poll-anonymous), ані тут, ані за id.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| options | GetPollVotesOptions | Ні |  |

## Відповідь

Повертає: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getPollVotes'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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