## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| id | string | Так |  |
| options | const CreateV2PageReactOptions& | Так |  |

## Відповідь

Повертає: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## Приклад

[inline-code-attrs-start title = 'Приклад createV2PageReact'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreateV2PageReactOptions options;
options.setResultType(utility::conversions::to_string_t("emoji"));

api->createV2PageReact(
    utility::conversions::to_string_t("my-tenant-123"),
    utility::conversions::to_string_t("https://example.com/blog/my-post"),
    utility::conversions::to_string_t("post-123-comment-456"),
    options
).then([](std::shared_ptr<CreateV1PageReact> result) {
    if (result) {
        ucout << U("Page react created successfully") << std::endl;
    }
}).wait();
[inline-code-end]