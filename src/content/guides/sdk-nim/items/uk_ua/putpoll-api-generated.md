Додає опитування до коментаря або встановлює повний стан опитування, яке вже існує.

Опції зіставляються за id: опція, надіслана з id існуючої опції, зберігає свої голоси (і отримує нову мітку та позицію), опція без id додається, а наявні опції, відсутні у списку, видаляються разом із поданими за них голосами.

Якщо не залишити жодного існуючого id опції в опитуванні, що має голоси, усі вони будуть видалені, тому це потребує replaceVotes=true.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| commentPollPutInput | CommentPollPutInput | Ні |  |
| replaceVotes | bool | Ні |  |

## Відповідь

Повертає: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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