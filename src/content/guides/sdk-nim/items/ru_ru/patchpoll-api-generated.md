Изменяет опрос на месте, сохраняя его счётчики: изменить вопрос, переименовать вариант, закрыть или снова открыть его,
или изменить то, кто может видеть голосовавших. Варианты адресуются по id — чтобы добавить, удалить или изменить их порядок, отправьте PUT с полным списком.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPatch | CommentPollPatch | Нет |  |

## Ответ

Возвращает: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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