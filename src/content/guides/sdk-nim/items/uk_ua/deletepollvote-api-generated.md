Скасувати голос. Варіант, за який він був відданий, повертає свій підрахунок.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| id | string | Ні |  |

## Відповідь

Повертає: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад deletePollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "Голос успішно видалено"
else:
  echo "Не вдалося видалити голос, статус: ", httpResponse.status
[inline-code-end]