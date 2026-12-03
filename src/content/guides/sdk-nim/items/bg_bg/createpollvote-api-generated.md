Записва глас в анкета или премества съществуващ глас към друга опция. Гласоподавател има най-много един глас на
анкета, така че повторно извикване за същия гласоподавател премества неговия глас, вместо да добавя нов.

Това спазва настройките на анкетата на сайта: ако гласуването е разрешено само за влезли потребители, глас с
само anonUserId се отхвърля, а анонимните гласове са ограничени по скорост по IP на анкета.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Не |  |

## Отговор

Връща: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Гласуването не бе успешно: ", httpResponse.status
[inline-code-end]