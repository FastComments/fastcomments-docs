Переводит указанные комментарии на язык виджета. Доступно только в том случае, если у соответствующего правила настройки виджета параметр Comment Translation установлен в значение Automatic или Manual.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| commentTranslationsRequest | CommentTranslationsRequest | Да |  |
| options | const TranslateCommentsOptions& | Да |  |

## Ответ

Возвращает: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CommentTranslationsResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример translateComments'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CommentTranslationsRequest translationsRequest;
translationsRequest.setTargetLanguage(U("es"));

TranslateCommentsOptions options;
options.setFallbackToOriginal(true);

api->translateComments(
    U("my-tenant-123"),
    U("article-42"),
    translationsRequest,
    options
).then([](std::shared_ptr<CommentTranslationsResponse> result) {
    if (result) {
        for (const auto& translation : result->getTranslations()) {
            std::wcout << U("Translated: ") << translation.second << std::endl;
        }
    }
}).then([](pplx::task<std::shared_ptr<CommentTranslationsResponse>> t) {
    try {
        t.get();
    } catch (const std::exception& e) {
        std::cerr << U("Translation failed: ") << e.what() << std::endl;
    }
}).wait();
[inline-code-end]