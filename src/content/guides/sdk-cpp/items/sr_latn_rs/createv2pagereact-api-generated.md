## Parametri

| Ime | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| urlId | string | Da |  |
| id | string | Da |  |
| options | const CreateV2PageReactOptions& | Da |  |

## Odgovor

Vraća: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## Primer

[inline-code-attrs-start title = 'Primer za createV2PageReact'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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