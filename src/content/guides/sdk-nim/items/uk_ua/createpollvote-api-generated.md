Проголосуйте в опитуванні або перемістіть наявний голос до іншого варіанта. Учасник має щонайбільше один голос на
опитування, тому повторний виклик для того самого учасника переміщує його голос, а не додає новий.

Це дотримується налаштувань опитувань сайту: якщо голосування дозволено лише для авторизованих користувачів, голос лише з
anonUserId буде відхилено, а анонімні голоси обмежуються за частотою за IP на кожне опитування.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| createPollVoteBody | CreatePollVoteBody | Ні |  |

## Відповідь

Повертає: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Голосування не вдалося: ", httpResponse.status
[inline-code-end]