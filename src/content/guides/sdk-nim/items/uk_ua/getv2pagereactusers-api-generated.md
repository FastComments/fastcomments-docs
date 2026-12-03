## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| id | string | Ні |  |
| sso | string = "" | Ні |  |

## Відповідь

Повертає: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getV2PageReactUsers'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "Fetched page reactions users successfully"
else:
  echo "Failed to fetch page reaction users: ", httpResponse.status
[inline-code-end]