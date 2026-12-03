Премахва анкета от нейния коментар, заедно с всички подадени гласове. Самият коментар остава непокътнат.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |

## Отговор

Връща: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Пример

[inline-code-attrs-start title = 'deletePoll Пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "Анкетата е изтрита успешно: ", response.get()
else:
  echo "Неуспешно изтриване на анкетата, HTTP статус: ", httpResponse.status
[inline-code-end]