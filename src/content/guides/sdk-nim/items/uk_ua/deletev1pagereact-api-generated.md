## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| sso | string = "" | Ні |  |

## Відповідь

Повертає: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад deleteV1PageReact'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteV1PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  sso = ""
)

if response.isSome:
  echo "Page react deleted: ", response.get()
else:
  echo "Failed to delete page react: ", httpResponse.status
[inline-code-end]