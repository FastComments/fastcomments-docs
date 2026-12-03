Преводи дате коментаре у локал виџета. Доступно само када је одговарајуће правило прилагођавања виџета за Comment Translation постављено на Automatic или Manual.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| commentTranslationsRequest | CommentTranslationsRequest | Да |  |
| options | const TranslateCommentsOptions& | Да |  |

## Одговор

Враћа: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CommentTranslationsResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за translateComments'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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