Хто проголосував за який варіант. Анонімні опитування ніколи не повертають відповідь, опитування лише для адміністраторів повертають відповідь тільки для адміністратора або модератора.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| options | GetPollVotersOptions | Ні |  |

## Відповідь

Повертає: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getPollVoters'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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