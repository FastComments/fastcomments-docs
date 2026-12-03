Перекладає вказані коментарі мовою віджета. Доступно лише тоді, коли відповідне правило налаштування віджета має Comment Translation зі значенням Automatic або Manual.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| commentTranslationsRequest | CommentTranslationsRequest | Ні |  |
| options | TranslateCommentsOptions | Ні |  |

## Відповідь

Повертає: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад translateComments'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.translateComments(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  commentTranslationsRequest = CommentTranslationsRequest(),
  options = TranslateCommentsOptions()
)

if response.isSome:
  let translations = response.get()
  echo "Переклади успішно отримано"
else:
  echo "Не вдалося перекласти коментарі: ", httpResponse.status
[inline-code-end]