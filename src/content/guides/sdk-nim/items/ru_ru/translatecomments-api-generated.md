Переводит указанные комментарии на язык виджета. Доступно только если в соответствующем правиле настройки виджета параметр Comment Translation установлен в значение Automatic или Manual.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| commentTranslationsRequest | CommentTranslationsRequest | Нет |  |
| options | TranslateCommentsOptions | Нет |  |

## Ответ

Возвращает: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Пример

[inline-code-attrs-start title = 'Пример translateComments'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.translateComments(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  commentTranslationsRequest = CommentTranslationsRequest(),
  options = TranslateCommentsOptions()
)

if response.isSome:
  let translations = response.get()
  echo "Переводы успешно получены"
else:
  echo "Не удалось перевести комментарии: ", httpResponse.status
[inline-code-end]