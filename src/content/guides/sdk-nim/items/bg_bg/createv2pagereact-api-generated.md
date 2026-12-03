## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| id | string | Не |  |
| options | CreateV2PageReactOptions | Не |  |

## Отговор

Връща: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Пример

[inline-code-attrs-start title = 'Пример за createV2PageReact'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageResult, httpResponse) = client.createV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  options = CreateV2PageReactOptions()
)

if pageResult.isSome:
  let reactPage = pageResult.get()
  echo "Page reaction created successfully"
else:
  echo "Failed to create page reaction: ", httpResponse.status
[inline-code-end]