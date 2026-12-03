Prevodi dane komentare u jezik widgeta. Dostupno samo kada pravilo prilagodbe odgovarajućeg widgeta ima Comment Translation postavljeno na Automatic ili Manual.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| urlId | string | Da |  |
| commentTranslationsRequest | CommentTranslationsRequest | Da |  |
| options | const TranslateCommentsOptions& | Da |  |

## Odgovor

Vraća: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CommentTranslationsResponse.h)

## Primjer

[inline-code-attrs-start title = 'Primjer za translateComments'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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