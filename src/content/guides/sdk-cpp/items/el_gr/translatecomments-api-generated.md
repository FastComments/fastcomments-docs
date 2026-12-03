Μεταφράζει τα δοσμένα σχόλια στην τοπική ρύθμιση του widget. Διαθέσιμο μόνο όταν ο αντίστοιχος κανόνας προσαρμογής του widget έχει το Comment Translation ορισμένο σε Automatic ή Manual.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| urlId | string | Ναι |  |
| commentTranslationsRequest | CommentTranslationsRequest | Ναι |  |
| options | const TranslateCommentsOptions& | Ναι |  |

## Απάντηση

Επιστρέφει: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CommentTranslationsResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα translateComments'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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