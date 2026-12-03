Проголосуйте в опросе или переместите существующий голос на другой вариант. У избирателя не более одного голоса на
опрос, поэтому повторный вызов для того же избирателя перемещает его голос, а не добавляет новый.

Действуют настройки опросов сайта: если голосование разрешено только авторизованным пользователям, голос с одним лишь
anonUserId отклоняется, а анонимные голоса ограничиваются по частоте на IP на каждый опрос.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Нет |  |

## Ответ

Возвращает: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Голосование не удалось: ", httpResponse.status
[inline-code-end]