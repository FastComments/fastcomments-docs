Кой гласува за коя опция. Анонимните анкети никога не връщат отговор, а анкетите само за администратори връщат отговор само за администратор или модератор.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| options | GetPollVotersOptions | Не |  |

## Отговор

Връща: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за getPollVoters'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Гласувалите в анкетата са получени успешно"
else:
  echo "Неуспешно получаване на гласувалите в анкетата: ", httpResponse.status
[inline-code-end]