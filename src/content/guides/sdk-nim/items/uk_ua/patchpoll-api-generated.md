Редагуйте опитування на місці, зберігаючи його підрахунки: змініть запитання, перейменуйте варіант, закрийте або знову відкрийте опитування,
або змініть, хто може бачити голосуючих. Варіанти адресуються за id — щоб додати, видалити або змінити їх порядок, надішліть PUT з повним списком.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| commentPollPatch | CommentPollPatch | Ні |  |

## Відповідь

Повертає: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]