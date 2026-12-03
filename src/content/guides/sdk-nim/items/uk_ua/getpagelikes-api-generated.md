Кількість лайків для сторінки, опціонально з користувачами, які її лайкнули.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| includeUserInfo | PageReactIncludeUserInfo | Ні |  |

## Відповідь

Повертає: [`Option[GetPageLikesAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_likes_api_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад getPageLikes'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let likes = response.get()
  echo "Page likes: ", likes
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]