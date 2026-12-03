Кто проголосовал за какой вариант. Анонимные опросы никогда не возвращают ответ, опросы только для администраторов возвращают ответ только для администратора или модератора.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| options | GetPollVotersOptions | Нет |  |

## Ответ

Возвращает: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример getPollVoters'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Poll voters retrieved successfully"
else:
  echo "Failed to retrieve poll voters: ", httpResponse.status
[inline-code-end]