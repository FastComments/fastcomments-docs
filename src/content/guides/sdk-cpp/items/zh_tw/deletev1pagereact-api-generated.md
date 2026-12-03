## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| sso | string | 否 |  |

## 回應

回傳:[`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## 範例

[inline-code-attrs-start title = 'deleteV1PageReact 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("my-blog-post");
boost::optional<utility::string_t> sso = utility::string_t(U("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.example-token"));

api->deleteV1PageReact(tenantId, urlId, sso)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        if (result) {
            std::wcout << U("Page reaction deleted successfully") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            std::cerr << "Error deleting page reaction: " << e.what() << std::endl;
        }
    });
[inline-code-end]