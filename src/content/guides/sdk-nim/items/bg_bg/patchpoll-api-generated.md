Редактирайте анкета на място, запазвайки резултатите ѝ: променете въпроса, преименувайте опция, затворете или отворете отново анкетата,
или променете кой може да вижда гласувалите. Опциите се адресират по id - за да добавите, премахнете или пренаредите, изпратете PUT с пълния списък.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| commentPollPatch | CommentPollPatch | Не |  |

## Отговор

Връща: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример за patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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