Оттегляне на глас. Опцията, за която е подаден, си връща броя.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Не |  |

## Отговор

Връща: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за deletePollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "Гласът е изтрит успешно"
else:
  echo "Неуспешно изтриване на гласа, статус: ", httpResponse.status
[inline-code-end]