Прикрепите опрос к комментарию или задайте полное состояние опроса, который уже есть у комментария.

Опции сопоставляются по id: опция, отправленная с id существующей опции, сохраняет свои голоса (и получает новую метку и позицию), опция без id добавляется, а существующие опции, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если на опросе с голосами не оставить ни одного id существующей опции, все они будут удалены, поэтому требуется replaceVotes=true.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPutInput | CommentPollPutInput | Нет |  |
| replaceVotes | bool | Нет |  |

## Ответ

Возвращает: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]