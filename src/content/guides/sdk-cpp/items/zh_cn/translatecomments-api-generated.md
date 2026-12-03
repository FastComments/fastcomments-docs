将给定的评论翻译为组件的语言环境。仅当匹配的组件自定义规则将“评论翻译”设置为“自动”或“手动”时才可用。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| commentTranslationsRequest | CommentTranslationsRequest | 是 |  |
| options | const TranslateCommentsOptions& | 是 |  |

## 响应

返回：[`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CommentTranslationsResponse.h)

## 示例

[inline-code-attrs-start title = 'translateComments 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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