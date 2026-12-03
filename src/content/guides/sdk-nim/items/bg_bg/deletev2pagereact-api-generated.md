## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| id | string | Не |  |
| sso | string = "" | Не |  |

## Отговор

Връща: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Пример

[inline-code-attrs-start title = 'Пример за deleteV2PageReact'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "react-98765",
  sso = ""
)

if response.isSome:
  let pageReact = response.get()
  echo "Page reaction removed: ", pageReact
else:
  echo "Failed to remove page reaction: ", httpResponse.status
[inline-code-end]